# MongoDB Setup Notes for BrandGuard AI

## Requirement: Pre-creation of the Database

When connecting n8n to MongoDB using the system's connector and driver, **the database specified in the connection string must already exist**.

If the database does not exist, the driver will fail to establish a connection and will return an error.

### Example

For the connection string `mongodb://mongodb:27017/brandguard`, you must first connect to the MongoDB server and create the `brandguard` database.

This can be done, for example, through the `mongo-express` web interface (at `http://localhost:8081`) by clicking the "Create Database" button, or via the command line.