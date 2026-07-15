                Route 53
                    │
                    ▼
               CloudFront
                    │
                    ▼
    Application Load Balancer (ALB) & ASG
                    │
                    ▼
          EC2 (Nginx + PHP Portfolio)
                    │
        ┌───────────┴────────────┐
        ▼                        ▼
   DynamoDB               Nginx Logs
 (Contact Form)      /var/log/nginx/access.log
                              │
                              ▼
                    CloudWatch Agent
                              │
                              ▼
                     CloudWatch Logs
                              │
                              ▼
                    Lambda Subscription
                              │
                              ▼
                          Amazon S3
