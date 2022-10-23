# MongoDB Atlas

MongoDB is a NoSQL database that stores data in BSON format. MongoDB Atlas is a multi-cloud database platform that allows setting up, deploying and scaling a database. 

The document database is gathered into collections. Our database consists of 7 collections:
- Account
- Group
- Note
- Room
- Session
- User
- VerificationToken

Frequently accessed data is stored in the same place, allowing faster read operations.

# Prisma

Prisma is an Object-Relational Mapping for our MongoDB calls for our serverless functions. It has a custom Schema Definition Language(SDL) that automatically writes migrations and generates type-safe code. Prisma schema keeps the database schema in sync and maintains the existing data whenever there are changes within the schema models.
