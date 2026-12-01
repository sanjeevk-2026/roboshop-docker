FROM : maven3.5
WORKDIR /app
RUN mvn clean package
ENV CART_ENDPOINT=cart:8080 \
    DB_HOST=mysql   
CMD ["java", "-jar", "shipping.jar"]