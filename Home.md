# THAPI and Share My Health 
The THAPI project was created to Dockerize the HAPI Server with a Postgres 9.x database server and Tomcat app server.

THAPI builds on the great work by James Agnew and the HAPI Server he maintains as a reference Implementation for HL7 FHIR.

The HAPI RI uses the Derby in-memory database. Changing to Postgresql is an easy change and makes the server more scaleable.

However for the Share My Health Project we wanted to support multiple versions of FHIR. The most popular version in use today is DSTU2, often referred to by the Implementation Guide name: Argonaut.

Since Argonaut was released HL7 FHIR has gone through multiple releases: STU3 and now R4. 

To implement a Docker solution for multiple versions of FHIR there is an example project in the HAPI Repository. 
Check out the example project here: [https://github.com/jamesagnew/hapi-fhir/tree/master/example-projects/hapi-fhir-jpaserver-dynamic](https://github.com/jamesagnew/hapi-fhir/tree/master/example-projects/hapi-fhir-jpaserver-dynamic)

