### RESTaurant System Architecture

The RESTaurant system architecture comprises three Google Cloud Functions, one storage bucket, and a Firestore database. Due to the project's small scale, the cost parameters are also minimal. Using the Google Cloud Calculator, the following cost estimate summary was obtained:

#### Databases: Firestore
- Document Reads (per day): 10,000 ($0.00)
- Document Writes (per day): 500 ($0.00)
- Total Stored Data (per day): 10 GiB ($1.22)
- Location: São Paulo (southamerica-east1) (N/A)

#### Serverless: Cloud Functions
- Memory Allocated: 256 MiB (.167 vCPU) ($8.61)
- Requests per month (millions): 1 Million ($0.00)
- Cloud Functions version: 2nd gen (N/A)
- Region: southamerica-east1 (São Paulo) - Tier 2 (N/A)
- Average execution time per request (ms): 600 ms (N/A)
- Concurrent requests per instance: 1 (N/A)

#### Storage: Cloud Storage
- Total amount of storage: 10 GB ($0.33)
- Location type: Region (N/A)
- Location: São Paulo (southamerica-east1) (N/A)
- Storage class: Standard Storage (N/A)
- Source region: North America (N/A)
- Destination region: North America (N/A)

**Total estimated cost**: $10.15/month

To lower the cost, one would need to adjust the parameters. However, in a larger scale application, the parameters would need to adapt to the requirements and potential customers. Another approach to reducing costs is by opting for South America servers, as North American servers tend to be more expensive but depending on where the users are located this change could generate a lot of delays in the responses and be harmful to the service.