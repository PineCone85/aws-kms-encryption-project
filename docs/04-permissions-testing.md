---

# Step 4 – Permissions Testing

After uploading files, I needed to ensure that **access control and key permissions** were working correctly. This step validates that unauthorized users **cannot read or decrypt** files.

---

## Steps Taken

1. **Test Unauthorized Access**
   - Logged in as a different IAM user without key permissions.  
   - Tried to download or view an object in `project-kms-s3-bucket`.  
   - Received **Access Denied**, confirming that key restrictions were enforced.

2. **Test Authorized Access**
   - Logged back in as the IAM user designated as a key user.  
   - Successfully downloaded and decrypted the files.  

3. **Review IAM and Key Policies**
   - Checked the CMK key policy: ensured only the intended IAM users had **Encrypt/Decrypt** permissions.  
   - Checked bucket policy: confirmed it allowed access only to authorized users.

---

## Why This Matters

Testing permissions ensures that:  
- **Sensitive data is protected** against unauthorized access.  
- **Key policies** are correctly configured and enforce least privilege.  
- Security best practices for S3 encryption are applied.

---

## Next Step

With encryption verified and permissions tested, the **secure S3 environment using KMS** is complete. Future steps could include enabling **logging, versioning, or lifecycle policies** to further enhance security.
