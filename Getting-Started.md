I understand the provided information about installation and basic usage of Zalojs library.

Here's a summary:

**Prerequisites:**

* Node.js ([https://nodejs.org/en/download](https://nodejs.org/en/download))

**Steps:**

1. **Create Project:**

   ```bash
   mkdir myDir && cd myDir
   ```

2. **Initialize `package.json`:**

   ```bash
   npm init -y
   ```

3. **Install Zalojs library:**

   ```bash
   npm install zalojs
   ```

**Basic Usage:**

1. Create a configuration file (`config.json`) with the following structure:

   ```json
   {
       "groupid": "your-group/user-id",
       "groupname": "your-group/user-name",
       "headless": true
   }
   ```

   Replace placeholders with your actual group ID, group name, and set `headless` to `true` for headless mode.

2. For reference, an example configuration is provided:
https://github.com/DaQMinh/Zalojs/assets/114815151/97513989-cb13-460c-bfa0-b19de2eb0e89
   ```json
   {
       "groupid": "5701541405487732670",
       "groupname": "Testing",
       "headless": true
   }
   ```

Remember, the example configuration is for illustrative purposes only and should be replaced with your specific information. 