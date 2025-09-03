# Step 3 – Upload Files and Verify Encryption

With the **S3 bucket** created and default encryption enabled using my **CMK**, the next step was to **upload files** and confirm they were encrypted.

---

## Steps Taken

1. **Upload Test Files**
   - Navigated to the bucket `project-kms-s3-bucket`.  
   - Clicked **Upload** and added sample files (e.g., `test1.txt`, `test2.txt`).  
   - Left storage class and other settings as default.  
   - Clicked **Upload** to send files to S3.  

2. **Verify Encryption**
   - Selected an uploaded file.  
   - Checked **Properties → Encryption**.  
   - Confirmed that **SSE-KMS** was enabled and the **Customer Managed Key** (`project-kms-s3-key`) was used.  

3. **Optional Verification via CLI**
   - Used AWS CLI to check encryption metadata:
     ```bash
     aws s3api head-object --bucket project-kms-s3-bucket --key test1.txt
     ```
   - Looked for the field `"ServerSideEncryption": "aws:kms"` and `"SSEKMSKeyId"` to ensure the correct key was used.

---

## Why This Matters

Uploading and verifying files ensures that:  
- **All objects** in the bucket are encrypted by default.  
- The **CMK** is being correctly applied.  
- Compliance and audit requirements for encryption are met.

---

## Next Step

With files encrypted, the next step is to **test permissions** to verify that only authorized users can access and decrypt objects.
