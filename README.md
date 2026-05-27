### Project
Bookstore : https://developers.sap.com/tutorials/cp-cap-java-service-reuse.html


### How to run
Run locally with h2 database:
```sh
mvn spring-boot:run
```

Run locally with hana database (not stable):
```sh
# first
cds deploy --to hana:bookstore-hana --store-credentials

# then either 
mvn spring-boot:run -Dspring-boot.run.profiles=cloud
# or
cds bind --profile hybrid --exec mvn spring-boot:run -- -Dspring-boot.run.profiles=cloud 
```

Deploy on CF to run with hana:
```sh
# first
cds deploy --to hana:bookstore-hana --store-credentials
# then
mbt build -t gen --mtar mta.mtar
cf deploy mta.mtar
```