# Phạm Huy Hoàng

I study Information Security at the University of Information Technology, VNU-HCM. My work focuses on **application security** and **DevSecOps**. I like to trace a security finding back to the code, fix it, and check the result in the next build.

[Portfolio](https://hz3r0g.github.io/) · [Web security lab notes](https://github.com/hz3r0g/portswigger-writeup)

## Featured project

### [DevSecOps Security Platform](https://github.com/hz3r0g/devsecops-security-platform)

I built a Jenkins pipeline that runs API tests, evaluates five security reports, and publishes the results to a live dashboard.

In one experiment, I used a multi-stage Docker build to keep npm and npx out of the Node.js runtime image. Trivy reported **51 findings in build #6 and 0 in build #7** for that image.

[Compare the builds](https://github.com/hz3r0g/devsecops-security-platform#what-changed-between-builds) · [View the dashboard](https://github.com/hz3r0g/devsecops-security-platform/blob/main/docs/images/dashboard.jpg)

## Team projects

- **[Node.js security fixes](https://github.com/MQuan267/dvna-nodejs-secure-a1-a6)** · Our team reviewed and fixed issues across six OWASP Top 10 (2017) categories in a deliberately vulnerable Express app.
- **[Encrypted health records](https://github.com/hz3r0g/NT219_PROJECT)** · We built a Python prototype that uses ciphertext-policy attribute-based encryption (CP-ABE) to control which staff members can decrypt a record.
