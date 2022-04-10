### Procedures:

For the first sprint, our client requested that we create a register and login system for their platform which will then lead to a landing page. We have chosen the user profile as a landing page so we will have to collect additional information for that page. We will create a database that stores and secures user credentials alongside the additional information, then use those details for the authentication process when logging in users.

### Business Rules:

A user can register one and only one account, an account can only be registered under one and only one user.
A user can recover one and only one password, a password can only be recovered by its user.


### Initial development:

--Image goes here


### Initial development issues:

1. Where is the answer to the recovery question stored?
2. The attributes(degree and faculty ) in the USER entity are redundant and may give rise to storage issues.
3. Password attribute is redundant and might cause a data anomaly.



### Initial development resolve:

1. Since the answer is used when retrieving the password, the ANSWER entity will  store the answer key which can be used to retrieve the password.
1. Creating the FACULTY  and COURSE and QUALIFICATION entities will be able to store the required data and eliminate the data redundancy.
1. Password is now stored in the PASSWORD entity.


### Updated Business Rules:

* A user can register one and only one account, an account can only be registered under one and only one user.
* A user can recover one and only one password, a password can only be recovered by its user.
* A user can only belong to one faculty, a faculty can have many users.
* A password can be recovered using only one answer key, an answer can be used to find many passwords. 
* A user can create one password, passwords can only be created by one user
* A single faculty consists of many titles, each title belongs to only one faculty.
* A title can be used in many degrees, each degree can only have one title.
* Each faculty contains many degrees, each degree belongs to at least one faculty

### Updated ERD:
--Image here



### Updated ERD issues:

Notes: 
* The cardinalities will be added to the final diagram. 
* The extra entities were added to combat the issues regarding data redundancies.

### Final Business Rules:

* A user can register one and only one account, an account can only be registered under one and only one user.
* An account has one and only one password, a password has one and only one account.
* A user can recover one and only one password, a password can only be recovered by its user.
* A password can be recovered using one and only one answer, an answer can be used to recover one or many passwords.
* A user has one and only one educational program, an educational program can have zero to many users.
* An educational program has one and only one degree, a degree has one to many educational programs.
* An educational program has one and only one degree type, a degree type has one to many educational programs.
* An educational program belongs to one and only faculty, a faculty has one to many educational programs.

