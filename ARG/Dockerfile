ARG version
FROM almalinux:${version:-9}
ARG env="dev" \
    project="expenses" \
    test="yes"
ENV env=${env} \
    project=${project}
RUN echo "Env is: ${env}, Project is: ${project}, Version: ${version}"
CMD ["sleep", "200"]