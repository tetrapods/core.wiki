This is a line oriented format.  Upon each line there can be
directives, tags, and comments.

      # example
      java package io.tetrapod.protocol.sample
      java outdir "../src"
      javascript out "../webContent/protocol/sample.js"

      service Sample @version(1) @id(999)
      default security protected 
      
      const int GLOBAL_CONST = 42
      error USER_UNKNOWN, WRONG_PASSWORD

      enum int LoginType.LOCAL    = 1
      enum int LoginType.EXTERNAL = 2
      enum int LoginType.ADMIN    = 3

      flag int UserFlags.ADMIN   = 1
      flag int UserFlags.SYSTEM  = 2
      flag int UserFlags.BANNED  = 4
            
      // A simple password based login
      public request Login 
         1: string username            
         2: string password @sensitive // won't appear in logging statements
         3: LoginType loginType
         
      public response Login
         1: int accountId
         2: string authToken
         3: UserFlags flags
         
      internal message Users.Update
         1: int accountId
         2: int entityId
         3: byte status
         
         const byte LOGGED_IN = 1 
         const byte LOGGED_OUT = 2 

comments
--------

Comments are until the end of line, starting with two slashes //. or starting with #.

* Comments starting with *#* are purely discarded.  They are for comments inside the
  .def file.

* Comments starting with *//* are preserved and attached to the directive they share a 
line with, or if they are on a line by themselves then the immediately 
following directive.  Multiple sequential comments are combined.  What 
happens then is up to the language generator although in general the 
idea is that becomes the in-code comment for the generated element.
 
tags
----

Tags are used for a number of miscellaneous directive-level features.
Their general format is 

* @tagname("comma", "separated", "list")
* the comma-separated list is optional
* the elements of the list do not need to be quoted if they are just 
  numbers and letters
  
The currently used tags are:
* @id(N) : manually sets the id to N (otherwise the name is hashed).  Required for services, optional on classes
* @version(N)  : sets the version to N.  Required for services
* @web(NAME)
  * on a service, turns on web routing with NAME as a prefix to all routes
  * on a request, turns on web routing with service refix + NAME being the name of the route.  May be deprecated.
  * on a field, sets the field's name to NAME for json web serialization (default is the field name)
* @noweb : on a field, marks it as being left out of the json serialization, means it will be at default
* @sensitive : field data is left out of default logging, being replaced by ~
* @authToken : for protected requests, sets the field which encodes the authentication.  If not given assumes there is a field call authToken
* @authId : for protected requests, sets the field which encodes the accountId used for authentiction.  If not given assumes there is a field called accountId.
* @webapi : can only be attached to a constant string.  marks that string as a route that will be delivered to the generic route handler for this service.  Is an alternative to using @web() on a request name.  Using @webapi sends full headers, params, and body to the generic handler, and so is required when integrating with an external service (eg github webhooks) where you want to capture data with its own format.

directives
----------

There are quite a few directives although they have just a few groups.

  * the class directives define request, response, messages, and structs
  
  * the field messages define instance fields and consts
  
  * miscellaneous one-off directives to pass options to the language processors
    and do overall configuration 

   
class directives
----------------

SECURITY {request|response|struct} NAME
  * eg: public request Login
  * generates a request, response, or struct of name NAME
  * responses typically have the same name as the request
  * tags: can have @id, @web (see tags)
  
SECURITY message SUB.NAME
  * generates a message of name NAME
  * also generate a subscription of name SUB and makes this message a part of it
  * the SUB. is optional
  * tags: can have @id, @web (see tags)
  
SECURITY
  * _public_ means available to an unauthenticated user (and admin, and all services)
  * _protected_ means available to an authenticated user (and admin, and all services)
  * _internal_ means available to all services (and admin)
  * _private_ means available to just the specific services (and not admin)
  * _admin_ means available just to the admin (and not anyone else)
  * security is optional
  
field directives
----------------

TAG: TYPE NAME = DEFAULT
  * defines a field of type TYPE, with name NAME, at tag TAG.  it gets initialized 
    to the given default value
  * specifying a default value is options
  * must be defined after a class directive, belongs to that class
  * tags: accepts @web, @noweb, @id (see tags section)

TYPES
  * primitives: boolean, byte, int, long, double, string
  * structs: any struct
  * collections: append [] to the type to make it an array, or <list> to make it a
    list.  The wire format is the same for both, it's up to the language if there is
    a difference (in Java a list a List type)

const directives
----------------
   
const TYPE NAME = DEFAULT
  * Specifies a constant.  Not specifying a default will not cause an error in the code
    generator but will in the compiled code fo most languages

enum TYPE ENUMNAME.NAME = DEFAULT
  * Specifies a enumeration constant. Enums can be ints, longs, or strings.  ENUMNAME can then
    appear in structs and classes.  They are transmitted over the wire as their base type but their
    in memory representation may be richer.  For example in Java they are implemented as native
    Java enums.

flag TYPE FLAGNAME.NAME = DEFAULT
  * Specifies a bitmask flag constant. Flags can be ints or longs.  FLAGNAME can then
    appear in structs and classes.  They are transmitted over the wire as their base type but their
    in memory representation may be richer.
  * In Java instance variables of transmitted structs are of the FLAGNAME type and never null (they default
    to everything unset).  In Javascript instance variables of transmitted structs are just the bast type 
    (int or long) and you need to manually convert them to use the richer api.  Examples:
```
Java: 
  FLAGNAME flags = someRequest.flags; // or FLAGNAME.on(someRequest.flags.value);
  flags.set(FLAGNAME.name1|FLAGNAME.name2);
  flags.unset(FLAGNAME.name2);
  System.out.println(flags.isAllSet(FLAGNAME.name1 | FLAGNAME.name2)); // false

Javascript: 
  var flagsConst = server.consts[CONTRACTNAME].FLAGNAME;
  var flags = flagsConst.on(someRequest.flags);
  flags.set(flagsConst.name1|flagsConsts.name2); 
  // OR you can use strings of the const names to specify the consts, eg:
  flags.set("name1", "name2"); 
  flags.unset(flagsConst.name2);
  console.log(flags.isAllSet(flagsConst.name1|flagsConst.name2)); // false
```

error NAME = DEFAULT
  * specifies an error with a specific error code
  
error NAME1, NAME2, NAME3, ...
  * specifies a number of errors, each with no specified code (the name will be hashed)
  
  
misc directives
----------------

java package PACKAGENAME
   * specifies that if compiled for Java the service is to be placed in PACKAGENAME package

java outdir SOURCEDIR
   * specifies that if compiled for Java the root is the source tree is SOURCEDIR

javascript out FILENAME
   * specifies that a (single) javascript protocol definition file is to be saved to FILENAME

service NAME @version(V)
  * service with name of NAME and version of V
  * tags: can have @id, @web (see tags)
  
global scope
  * reintroduces global scope for putting global constants and errors at the end
    of the file 
     
default security SECURITY
  * set the default security level to SECURITY (see class directive)