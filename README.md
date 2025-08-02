# ☁️ Serverless Contact Form - AWS Lambda + API Gateway + DynamoDB

This project is a **fully serverless web application** hosted on AWS, where users can submit a contact form. On submission, the data is stored securely into a **DynamoDB** table using a **Lambda function** triggered via **API Gateway**.

---

##  Preview

<img src="images/front1.jpg" width="500">

---

## 🔧 Tech Stack

- **Frontend**: HTML5, CSS, JavaScript
- **Backend**: AWS Lambda (Python)
- **API Interface**: AWS API Gateway
- **Database**: AWS DynamoDB
- **Deployment Type**: Fully Serverless

---

## 🚀 Project Structure

```bash
📁 serverless-contact-form/
├── contactus.html          # Form UI
├── success.html            # Thank you page
├── lambda_function.py      # AWS Lambda Python function
├── README.md
├── requirements.txt        # (optional if boto3 used externally)
└── .gitignore

💡 How it Works
User fills out the Contact Form in contactus.html.

On clicking "Submit", a POST request is sent to the API Gateway.

API Gateway triggers the Lambda function.

Lambda parses the form and inserts it into a DynamoDB table.

Lambda returns success.html to the user.

### 🧪 Test the Workflow
🛠️ Deploy Steps (Manually or via Terraform/SAM/CloudFormation):
Create a DynamoDB Table (e.g., yashtable).

Create a Lambda Function using lambda_function.py.

Configure an API Gateway:

Method: GET returns contactus.html

Method: POST calls Lambda and returns success.html

Enable CORS if needed.

Set Lambda permissions to allow dynamodb:ExecuteStatement.

### 🐍 Sample Lambda Function Overview

def insert_record(formbody):
    formbody = formbody.replace("=", "' : '").replace("&", "', '")
    formbody = "INSERT INTO yashtable value {'" + formbody + "'}"

    client = boto3.client('dynamodb')
    return client.execute_statement(Statement=formbody)

✅ Requirements
Install Python dependencies if testing locally:

pip install boto3
✨ Output
User sees a smooth animated form.

Data is safely written into DynamoDB.

Success animation/response page shown.

<img src="images/last1.jpg" width="500">

<img src="images/last2.jpg" width="500">

<img src="images/last3.jpg" width="500">