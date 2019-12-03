# Manage code quality and security policies
## monitor code quality

### CI ENV
The CI build should be executed as part of the pull request (PR-CI) process and once the merge is complete. Typically, the primary difference between the two runs is that the PR-CI process doesn't need to do any of the packaging/staging that is done in the CI build. These CI builds should run static code analysis tests to ensure that the code is following all rules for both maintenance and security. Several tools can be used for this.

Visual Studio Code Analysis and the Roslyn Security Analyzers

Checkmarx - A Static Application Security Testing (SAST) tool

BinSkim - A binary static analysis tool that provides security and correctness results for Windows portable executables

### Dev / Test Env
One tool to consider for penetration testing is OWASP ZAP. OWASP is a worldwide not-for-profit organization dedicated to helping improve the quality of software. ZAP is a free penetration testing tool for beginners to professionals. ZAP includes an API and a weekly docker container image that can be integrated into your deployment process. Refer to the oswa zap vsts extension repo for details on how to set up the integration. Here we're going to explain the benefits of including this into your process.