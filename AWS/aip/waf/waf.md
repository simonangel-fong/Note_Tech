# Security: WAF

[Back](../index.md)

- [Security: WAF](#security-waf)
  - [WAF](#waf)
    - [Web Access Control List](#web-access-control-list)
    - [Use Case: Fixed IP while using WAF with a Load Balancer](#use-case-fixed-ip-while-using-waf-with-a-load-balancer)

---

## WAF

- `Web Application Firewall(WAF)`
  - a managed **security service** that monitors, filters, and blocks **HTTP(S) traffic at Layer 7** to protect web applications and APIs from common exploits, bots, and floods.

- Protects your web applications from **common web exploits** **(Layer 7)**
- `Layer 7` is `HTTP` (vs Layer 4 is TCP/UDP), so ALB only.
- Deploy on
  - Application Load Balancer(Not NLB)
  - API Gateway
  - CloudFront
  - AppSync GraphQL API
  - Cognito User Pool

---

### Web Access Control List

- Define `Web ACL (Web Access Control List)` Rules:
  - **IP Set**: up to 10,000 IP addresses – use multiple Rules for more IPs
  - HTTP **headers**, HTTP **body**, or **URI** strings Protects from common attack:
    - **SQL injection** and **Cross-Site Scripting (XSS)**
  - **Size constraints**, **geo**-match (block countries)
  - **Rate-based rules** (to count occurrences of events): for `DDoS` protection

- `Web ACL` are **Regional**
  - except for `CloudFront`

- A `rule group` is a **reusable set of rules** that you can add to a web ACL

---

### Use Case: Fixed IP while using WAF with a Load Balancer

- `WAF` does not support the `Network Load Balancer (Layer 4)`
- `ALB` does not have **fixed IP**
- Solution:
  - can use `Global Accelerator` for **fixed IP** and `WAF` on the `ALB`

![waf_fixed_ip_alb](./img/waf_fixed_ip_alb.png)
