ARG version
FROM almalinux:${version:-9}
ARG env="dev" \
    project="expenses" \
    test="yes"
ENV course=${env} \
    trainer=${project}
RUN echo "Env is: ${env}, Project is: ${project}, Version: ${version}"
CMD ["sleep", "200"]