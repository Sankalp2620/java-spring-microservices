#deploying the analytics service to tomcat servertomcat:9.0 and add commends to understand the dockerfile
FROM tomcat:9.0

# Copy the built WAR file from the target directory to the Tomcat webapps directory
COPY ./target/analytics-service.war /usr/local/tomcat/webapps/analytics-service.war

# Expose port 8080 to allow access to the Tomcat server
EXPOSE 8080

# Set the default command to run the Tomcat server
ENTRYPOINT [ "executable" ]

# Start Tomcat server
CMD ["catalina.sh", "run"]
