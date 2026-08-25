# cloud
- Cloudflare is a global internet infrastructure and security company.

In simple words:

 - Cloudflare sits between your users and your server and helps make your website faster, safer, and more reliable.

 -  2. why do we need cloudflare?

   - Cloudflare provides a content delivery network (CDN) that caches your website's static content on servers around the world, reducing latency and improving load times for users.

   - It offers DDoS protection, which helps prevent malicious attacks that can take your website offline.

   - Cloudflare also provides SSL/TLS encryption, ensuring secure connections between your users and your server.

   - It includes performance optimization features, such as image compression and minification of CSS and JavaScript files.

   - Cloudflare's analytics give you insights into your website traffic and security threats.



_
                       ┌── Cloudflare ──→ Server
                    │
User ───────────────┤
                    │
                    └── Edge Network


- 3. Cloudflare's Major Features 

1. DNS 
2. CDN
3. DDoS Protection
4. Web Application Firewall (WAF)
5. SSL/TLS
6. Caching
7. Reverse Proxy
8. Workers
9. Zero Trust

- Cloudflare in an interview 

Cloudflare is a global cloud and network infrastructure platform that provides services such as DNS, CDN, caching, DDoS protection, WAF, SSL/TLS, and edge computing. It sits between users and origin servers to improve website performance, security, and reliability.

- "Cloudflare is a hosting comapany that provides a content delivery network (CDN) and security services to protect websites from DDoS attacks and other online threats. It also offers performance optimization features to improve website speed and reliability."

                    USER
                      │
                      ↓
                ┌───────────┐
                │ CLOUDFLARE│
                └───────────┘
                 │    │    │
                 │    │    └── WAF
                 │    └─────── CDN / Cache
                 └──────────── DNS / Proxy
                      │
                      ↓
                YOUR SERVER
                      │
                      ↓
                   DATABASE


- Real world example of Cloudflare

React frontend
+
Node.js backend
+
MySQL database

-   Architecture 

                    INTERNET
                        │
                        ↓
                  Cloudflare
              ┌─────────┼─────────┐
              │         │         │
             DNS       CDN       WAF
              │         │         │
              └─────────┼─────────┘
                        ↓
                  Node.js API
                        ↓
                     MySQL




