ROM redhat/ubi9

LABEL maintainer=Yuvraj

RUN yum install -y httpd && \
    yum clean all && \
    rm -rf /var/cache/yum

#ADD https://www.w3schools.com/html/html_example.asp /var/www/html
#RUN curl -o /var/www/html/index.html https://www.w3schools.com/html/html_intro.asp

RUN sed -i 's/Listen 80/Listen 8080/g' /etc/httpd/conf/httpd.conf


#Copy your index.html after httpd is installed
COPY index.html /var/www/html/index.html

# Set proper permissions
RUN chown -R apache:apache /var/www/html /var/log/httpd/ /run/httpd/ && \
    chmod -R 755 /var/www/html /var/log/httpd/ /run/httpd

# Expose port 8080
EXPOSE 8080

# Mount volume (optional for persistent web content)
VOLUME /var/www/html

# Switch to apache user
USER apache

# Start Apache in foreground
CMD ["/usr/sbin/httpd", "-D", "FOREGROUND"]
