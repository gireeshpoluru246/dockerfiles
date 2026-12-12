FROM almalinux:9
RUN dnf install nginx -y
# create roboshop user
RUN useradd roboshop
USER roboshop
CMD ["sleep", "2000"]