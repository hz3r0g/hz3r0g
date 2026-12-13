# Phạm Huy Hoàng

I study Information Security at the University of Information Technology (UIT), VNU-HCM. I focus on **DevSecOps and application security**, from fixing bugs in Node.js apps to automating security checks in CI/CD.

[Portfolio](https://hz3r0g.github.io/) · [Web security lab notes](https://github.com/hz3r0g/portswigger-writeup)

## Featured project

### [DevSecOps Security Platform](https://github.com/hz3r0g/devsecops-security-platform)

I built a Jenkins pipeline that runs API tests, evaluates five security reports, and publishes the results to a live dashboard.

Two changes I tested in the lab produced measurable results.

| Change | What I measured | Before → After |
| --- | --- | --- |
| Removed npm and npx from the runtime image with a multi-stage Docker build | Trivy image findings | **51 → 0** |
| Same image change | Components in the CycloneDX SBOM | **284 → 86** |
| Added a response header with Helmet | OWASP ZAP passive alerts on two API routes | **1 → 0** |

The image comparison covers builds #6 and #7. The header check covers builds #8 and #9.

[Compare the builds](https://github.com/hz3r0g/devsecops-security-platform#what-changed-between-builds) · [View the dashboard](https://github.com/hz3r0g/devsecops-security-platform/blob/main/docs/images/dashboard.jpg)

## Team projects

- **[Node.js security fixes](https://github.com/MQuan267/dvna-nodejs-secure-a1-a6)** · I worked on user search and connectivity fixes in DVNA, a deliberately vulnerable Express app. Our team covered six OWASP Top 10 (2017) categories.
- **[Encrypted health records](https://github.com/hz3r0g/cp-abe-health-records)** · We built a Python prototype that uses ciphertext-policy attribute-based encryption (CP-ABE) to control which staff members can decrypt a record.
- **[Cinema Ticket Booking](https://github.com/hz3r0g/cinema-ticket-booking)** · We built a web app for browsing films and booking tickets online.
- **[Wreck-It-Ship](https://github.com/hz3r0g/wreck-it-ship)** · We built a two-player online game in Unity and C# with turn-based matches.
