FROM eclipse-temurin:21-jre
LABEL maintainer="Sandro"
RUN mkdir -p /opt/PCTCD
WORKDIR /opt/PCTCD
COPY target/PCTCD-0.0.1-SNAPSHOT.jar /opt/PCTCD
CMD ["java", "-jar", "PCTCD-0.0.1-SNAPSHOT.jar"]
