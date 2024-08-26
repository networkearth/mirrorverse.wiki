## Problem to Solve:
Research data faces a unique challenge—unlike a company’s centralized data streams, researchers work in silos, collecting diverse datasets across many independent projects. Once published, data often sits unused, losing its potential to generate further insights. Meanwhile, managing and maintaining a centralized database is daunting and resource-intensive. Researchers need a way to collaborate on data, ensure it doesn’t get lost, and do it all in a way that’s scalable and affordable.

## System Architecture:
The architecture consists of four core components that work together to provide a scalable and flexible system for researchers:

1. **Backup S3**: 
   - All uploaded files are stored in a backup S3 bucket, named by their MD5 hashes. This ensures that data is securely backed up and can be referenced by the system at any time.
   
2. **Branch-Specific S3**: 
   - Each researcher or team can set up their own branch-specific S3 bucket. This acts as their personal workspace where they can pull data, experiment, and make updates without affecting the main database.

3. **Athena on Top**: 
   - Each S3 bucket is connected to Amazon Athena, allowing for scalable querying and analysis of the data. This setup lets researchers perform complex analyses directly on the data stored in their branch-specific S3 buckets.

4. **Git Metadata Store**: 
   - The entire structure is captured in a Git-based metadata store. This store tracks the metadata, including which files belong to which partitions of data. Changes are versioned, allowing for easy tracking, reviewing, and merging of updates.

## And These Components Are Glued Together with the Following Haven CLI Toolkit:
1. **Init**: 
   - Set up a new S3 bucket for your branch, connecting it to Athena with your credentials.
   
2. **Push**: 
   - Given new data, this command checks that you're following the appropriate schema (if data is already present), generates MD5 hashes for each file, updates metadata in Git, and uploads files to the S3 backup.

3. **Pull**: 
   - Fetch specified partitions or directory structures from the backup S3 into your Athena-connected S3 for your branch. This command intelligently updates only changed data.

4. **Delete**: 
   - Remove partitions or tables from your branch's database.

5. **Teardown**: 
   - Clean up your Athena and S3 environment when you’re done with development.

## This System Would Give You These Capabilities:
1. **Custom Data Handling**: 
   - Researchers can clone the database and create their own sandbox environment, allowing them to experiment freely with their data.

2. **Version-Controlled Updates**: 
   - Any updates you make are tracked via Git, ensuring that changes are easy to review, rollback, and merge when appropriate.

3. **Seamless Transition to Production**: 
   - After working in your playground, you can go through a formal review process to merge your changes into the main production database.

4. **Efficient Data Management**: 
   - The system efficiently manages your data by only pulling or updating what has changed, saving time and resources.
