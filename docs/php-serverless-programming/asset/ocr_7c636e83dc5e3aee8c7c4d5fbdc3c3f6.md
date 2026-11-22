# Code Example: API Gateway and Lambda Function Integration

```
'''javascript
// AWS Lambda function for image processing
exports.handler = async (event) => {
// Image processing logic
// Store processed image in S3
return {
statusCode: 200,
body: JSON.stringify({ message: 'Image pro-
cessed and stored' }),
};
};

// AWS Lambda function for data storage
exports.handler = async (event) => {
// Data storage logic
// Retrieve or store data in the database
return {
statusCode: 200,
body: JSON.stringify({ message: 'Data stored
or retrieved' }),
};
```