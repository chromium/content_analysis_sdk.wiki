1. Run `ssg-keygen` and follow the instructions.
   - It should setup a public/private key pair
     - Private: `c:\Users\<username>\.ssh\id_rsa`
     - Public: `c:\Users\<username>\.ssh\id_rsa.pub`
2. Add the public key  to your GitHub account
   - `Top Right GitHub Menu` > `Settings` > `SSH and GPG Keys` > `New SSH key`
4. In terminal, replace `<username>` and enter:
   - `git clone git@github.com:chromium/content_analysis_sdk.git c:\src\content_analysis_sdk --config core.sshCommand="ssh -i c:\\Users\\<username>\\.ssh\\id_rsa"`