# Architectural Requirements
This project is for an API system useful for websites, written in C#.

# Architecture
This repository uses Clean Architecture pattern.

# Security
1. The APIs will be secured via JWT and OAuth
2. There will be the following types of groups:
    1. Super Admins
    2. Entity Owners
    3. Entity Admins

# Repositories

## Repository Coding Standards
Repository classes must meet the following criteria:
* Repositories must not implement any business logic excepting:
    + Generating SQIDs
    + Validating foreign keys
*  Methods need to use the following naming convention:
    + {method}{object}
    + Lists will append List to the method name
    + Any filters will be passed in as a class instead of parameters
* Methods are:
    + Add
    + Update
    + Suspend
        - Can only suspend when data is in CurrentStatus Active or Deleted
    + Delete
        - Can only delete when data is in CurrentStatus Suspended
    + Activate
        - Can  only Activate when data is in CurrentStatus Suspended

## Types of repositories supported
### Permanent Data Storage
All of the APIs need to support the following permanent data storage options, defined by the settings of the application:
1. SQL Server 
2. MariaDB
3. Postgresql

### CouchDB
CouchDB will be used for:
1. Caching
2. Incrementing/Decrementing 

###  Search
ElasticSearch will be used for providing search outside of simple matches.

### Reporting
Kibana will be used for any reporting
### Error logging
Sentry is used for logging

# Data 
## Rules
* Every table that isn't a join table will have an identity column for a primary key
* Every object that can be exposed publicly will use a value created using SQIDS.  
	* Any child record will include the parent iden tity as part of the SQID in order of parent, child, grandchild
	* SQIDs are case sensitive
* Every table will contain:
    + CreatedDate - DateTime that records when the data was created. Should be filled in at creation and never updated after.
    + ModifiedDate - DateTime that records when the record was last updated. Will be filled in at creation with the same value as DateCreated
    + CreatedBy - To indicate the user who created the data. Required
    + ModifiedBy - To indicate the user who udpated the data. Filled in with the CreatedBy value at creation
    + CurrentStatus - An small integer field used to indicate the status of the data. Statuses include:
        - Active
        - Suspended
        - Deleted
* When data is modified, it should be saved to a history table:
    + TableName is {sourcetablename}_History
    + Columns include:
        - Identity column
        - LoggedDate
        - LoggedBy
        - HistoricalData - This contains JSON of the existing value before it was updated.
* All delete requests are soft deletes and modify the CurrentStatus column 
* Any request for data should default to only showing Active data
* Only Entity Admins and Super Admins can see Suspended data, but they need to specifically include that filter in their request
* Only Super Admins can see deleted data, but they need to specifically include that filter in their request

# Table Information
This section defines the unique data structures for the project. Any table created from this should follow all of the data rules. Any repository for these tables should follow repository rules.

## EnrolledEntity
This table represents a distinct entity. Users belong to these entities and rated objects belong to these entities. Rated object identifiers must be unique within an entity.
* EntityName
* EntityDescription
* EntityURL
* EntityOwner
    + Ties back to the UserTable

## EnrolledEntityAPIs
This is where API keys are stored for use by the entity
* EntityIdentifier
* API
* Secret

### Rules
When an EnrolledEntity is created, it must have an entity owner added. That entity owner is automatically added to the UserEnrolledIdentity table and marked as EntityAdmin

## UserTable
This represents users who have subscribed via OAuth and the data collected from them
* OauthId
* EmailAddress
* FirstName
* LastName

## UserEnrolledEntity
A join table between EnrolledIdentity and UserTable. Users can be added to multiple identities. 
In addition to the required fields and those that make this a one to many join table, it should also include a flag to indicate:
* EntityOwner
    + Any user who is not an Entity Owner and that is not already a Super Admin is an Entity Admin

## RatedObject
This is the object that is being rated.
* EntityIdentifier
* ObjectIdentifier
* NumberOfRatings
    + This is an int
* RatingTotal
    + This is the total value of ratings applied

## RatedObjectRatings
This is the history of the rated objects ratings
* RatedObjectId
* RatedUserIdentifier
* ScaleMinimum
    + This is a signed integer indicating the minimum rating value
* ScaleMaximum
    + This is a signed integer indicating the maximum rating value
* RatingGiven
    + This is the rating applied and must fall between the ScaleMinimum and ScaleMaximum
* RatingScore
    + This is a numeric value that stores the RatingGiven as  decimal value between ScaleMinimum and ScaleMaximum using the formula RatingGiven/(ScaleMaximum - ScaleMinimum)
    + Can be a calculated value if the database supports that
    + This value is added to the RatedObjectRatingTotal
# Controllers
Controllers should have
