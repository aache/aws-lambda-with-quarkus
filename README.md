Quarkus + AWS SAM Lambda Example

Build:
./mvnw package

Zip:
cd target
zip -r function.zip quarkus-app

Deploy:
sam build
sam deploy --guided