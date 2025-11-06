# Postman-API-Testing-Project - Postman, Newman & Jenkins CI/CD 

![Postman](https://img.shields.io/badge/Postman-API%20Testing-orange?logo=postman)
![Jenkins](https://img.shields.io/badge/Jenkins-CI%2FCD-blue?logo=jenkins)
![Newman](https://img.shields.io/badge/Newman-CLI%20Runner-success?logo=postman)
![Report](https://img.shields.io/badge/Report-HTML-green?logo=google-chrome)  

# 🚀 Overview  

This project demonstrates a complete API testing workflow using Postman, Newman, and Jenkins, simulating real-world QA automation pipelines.  
It covers API testing fundamentals, assertions, JWT authentication, environment variable management, and CI/CD integration.  

# ⚙️ Tools & Technologies 

Tool  	                         Purpose    
Postman  	                       Manual and automated API testing  
Newman  	                       Command-line collection execution and HTML reports  
Node.js  	                       Required runtime for Newman  
Jenkins  	                       Continuous Integration & scheduling using CRON jobs  
RESTful APIs  	                 For practical API request testing  

# 🧩 Features Implemented  

✅ GET, POST, PUT, PATCH, DELETE API requests  
✅ JWT (JSON Web Token) authentication handling  
✅ Environment variables (base URLs, tokens, etc.)  
✅ Negative testing (400, 404 error handling)  
✅ Assertions with JavaScript for:  
       Status code validation  
       Response body & headers  
       Response time validation  
✅ Saving response values into environment variables  
✅ Newman HTML & advanced reports generation  
✅ Jenkins integration for CI/CD  
✅ Scheduled test runs using CRON pattern  

# 🧪 How to Run the Project  

1️. Clone the Repository  
git clone https://github.com/rashmi824/Postman-API-Testing-Project.git  

2️. Install Dependencies  
Ensure Node.js is installed, then install Newman:    
npm install -g newman  

3️. Run Postman Collection via Newman    
newman run collections/API_Testing_Collection.postman_collection.json -e environments/QA_Environment.postman_environment.json -r html    

4️. Generate Advanced Newman Report    
newman run collections/API_Testing_Collection.postman_collection.json -e environments/QA_Environment.postman_environment.json -r cli,htmlextra    
Reports will be stored in the /reports folder.    

# ⚡ Jenkins Integration    

## Steps:    

1.Install Jenkins and necessary plugins  

2.Create a Freestyle project  

3.Configure Build Step to execute Newman command:  
newman run collections/API_Testing_Collection.postman_collection.json -e environments/QA_Environment.postman_environment.json -r html  

4.Add a CRON schedule (example: run every Monday 6 AM):  
H 6 * * 1  

5.Generate HTML report & attach it in Jenkins build results.  




