# Step 2 – Create an S3 Bucket with Default Encryption

Now that I created a **Customer Managed Key (CMK)** in KMS, the next step was to set up an **S3 bucket** that uses this key for encryption. This ensures that every file uploaded to the bucket is automatically encrypted.  

---

## Steps Taken

1. **Navigate to Amazon S3**
   - Open the AWS Management Console.  
   - Go to **S3** and click **Create bucket**.  

2. **Configure Bucket Settings**
   - Named the bucket: `project-kms-s3-bucket`.  
   - Selected the same AWS region as my CMK (keys are region-specific).  
   - Left other settings (like versioning and logging) at defaults for now.  

3. **Enable Default Encryption**
   - Under **Default encryption**, selected **AWS Key Management Service key (SSE-KMS)**.  
   - Chose **Customer managed key**.  
   - Selected the CMK I created earlier (`project-kms-s3-key`).  

4. **Finalize Bucket Creation**
   - Reviewed all settings.  
   - Created the bucket with encryption enabled by default.  

---

## Verification
- Checked the **bucket properties** and confirmed that **default encryption** was set to my CMK.  
- Noted that now, any object uploaded will automatically be encrypted with my key.  

---

## Why This Matters
Using a CMK for S3 encryption provides:  
- **Centralized control** of encryption keys.  
- The ability to enforce **who can use the bucket** and **who can use the key**.  
- An extra layer of protection compared to using only AWS-managed keys.  

---

## Next Step
With the bucket set up, the next step is to **upload files** and verify that encryption is working as expected.  
