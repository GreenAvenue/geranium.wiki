## Sample to run cloud-formation on localstack
```
aws cloudformation --endpoint-url=http://localhost:4581 \
create-stack --template-body file://template/dynamodb.template.yaml \
--stack-name create-test
```
```
arn:aws:cloudformation:us-east-1:000000000000:stack/create-test/9164fd5f-30bb-40a7-bb6d-36ee69eaa6c3
```
## View
![local_stack_bbd](https://user-images.githubusercontent.com/38580845/76643310-23e70b00-6598-11ea-9c4f-b8f5ed8f8887.png)
