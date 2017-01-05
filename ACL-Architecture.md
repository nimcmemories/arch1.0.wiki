1.  Role : All visitor to the site will have a common behavior that is "ROLE". 
    * Types of Role
      1. Administrator
      2. System (Menu, menu list) user. Specific to some feature only
      3. Report
      4. bill/account etc
    * Implementation
      1. Table used : t_role
      2. UI specific to this is not required.
    * Pending 
      NA

2.  User  : All visitor to the site will have a common behavior that is "ROLE". 
    * Types of User
      1. User with appropriate role
    * Implementation
      1. Table used : t_user
      2. UI specific to this is not required.
      3. Registration to site
      4. Authentication : local, LDAP, Active Directory server
    * Pending
      1. Registration
      2. Authentication LDAP

3. Events : Events can be anything which hits the (controller) server or any other event which needs to be authorized prior to the use.



