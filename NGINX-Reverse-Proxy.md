Configure NGINX as a reverse proxy for HTTP and other protocols, with support for modifying request headers and fine-tuned buffering of responses.
This article describes the basic configuration of a proxy server. You will learn how to pass a request from NGINX to proxied servers over different protocols, modify client request headers that are sent to the proxied server, and configure buffering of responses coming from the proxied servers.

1. **Introduction**
Proxying is typically used to distribute the load among several servers, seamlessly show content from different websites, or pass requests for processing to application servers over protocols other than HTTP.

2. **Passing a Request to a Proxied Server**
When NGINX proxies a request, it sends the request to a specified proxied server, fetches the response, and sends it back to the client. It is possible to proxy requests to an HTTP server (another NGINX server or any other server) or a non-HTTP server (which can run an application developed with a specific framework, such as PHP or Python) using a specified protocol. Supported protocols include FastCGI, uwsgi, SCGI, and memcached.

To pass a request to an HTTP proxied server, the proxy_pass directive is specified inside a location. For example:
 location /api/v1/ {
            proxy_pass http://node_app:3000;  # Forward requests to node_app on port 3000

 location /api/socket/ {
            proxy_pass http://node_app:3000;  # Forward requests to node_app on port 3000

 location / {
            proxy_pass http://web:3000;  # Forward requests to web service on port 3001

3. **Passing Request Headers**
By default, NGINX redefines two header fields in proxied requests, “Host” and “Connection”, and eliminates the header fields whose values are empty strings. “Host” is set to the $proxy host variable, and “Connection” is set to close.
To change these setting, as well as modify other header fields, use the [proxy_set_header](https://nginx.org/en/docs/http/ngx_http_proxy_module.html#proxy_set_header) directive. This directive can be specified in a [location](https://nginx.org/en/docs/http/ngx_http_core_module.html#location) or higher. It can also be specified in a particular [server](https://nginx.org/en/docs/http/ngx_http_core_module.html#server) context or in the [http](https://nginx.org/en/docs/http/ngx_http_core_module.html#http) block. For example:
  location /api/v1/ {
            proxy_pass http://node_app:3000;  # Forward requests to node_app on port 3000
            proxy_http_version 1.1;
            proxy_set_header Upgrade $http_upgrade;
            proxy_set_header Connection 'upgrade';
            proxy_set_header Host $host;
        }

 location /api/socket/ {
            proxy_pass http://node_app:3000;  # Forward requests to node_app on port 3000
            proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
            proxy_set_header Host $host;
            proxy_http_version 1.1;
            proxy_set_header Upgrade $http_upgrade;
            proxy_set_header Connection "upgrade";
        }

 location / {
            proxy_pass http://web:3000;  # Forward requests to web service on port 3001
            proxy_http_version 1.1;
            proxy_set_header Upgrade $http_upgrade;
            proxy_set_header Connection 'upgrade';
            proxy_set_header Host $host;
            proxy_cache_bypass $http_upgrade;
        }


**4. Workflow and Processes**
Data Flow: Describe how data flows through the system from the frontend to the backend and back.
Request Handling: Explain how incoming requests are processed, including routing, middleware, and controllers.
Business Logic: Describe where and how business logic is implemented.

**5. Configuration and Environment**
Configuration Files: Explain the configuration files used by the application (e.g., .env, config.js).
Environment Variables: List and explain the environment variables required by the application.
Environment Setup: Provide instructions for setting up different environments (development, staging, production).

**6. Database Management**
Database Connections: Explain how to set up and manage database connections.
Migrations: Detail the migration process, including tools used and how to run migrations.
Seeding: Describe how to seed the database with initial data.

**7. Testing**
Testing Frameworks: Postman
Writing Tests: Provide guidelines and examples for writing unit and integration tests.
Running Tests: Explain how to run the tests and interpret the results.

**8. Deployment**
Deployment Process: Detail the steps for deploying the application, including any CI/CD pipelines.
Environment Configuration: Explain how to configure environments for deployment.
Monitoring and Logging: Describe the tools and practices for monitoring the application and logging.

**9. Troubleshooting and FAQs**
Common Issues: List common issues and their solutions.
FAQs: Provide answers to frequently asked questions.

**10. Contribution Guidelines**
Code Standards: Outline coding standards and best practices.
Pull Request Process: Explain the process for submitting pull requests.
Review and Approval: Describe the code review and approval process.

**11. Additional Resources**
Links to Documentation: Provide links to documentation for the technologies and frameworks used.
Contact Information: Include contact information for further assistance or questions.