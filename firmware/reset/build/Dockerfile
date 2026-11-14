ARG ARTIE_BASE_IMG=thisarg/isrequired:latest
FROM ${ARTIE_BASE_IMG} AS BASE_IMG

# The build context is this directory, staged the same way as the eyebrows firmware: the
# firmware source and the ArDK firmware libraries are copied into ./tmp first (by a task's
# dependency-files). No task builds this firmware yet.
COPY ./tmp/src /pico/src
COPY ./tmp/leds /pico/src/leds
COPY ./tmp/errors /pico/src/errors
COPY ./tmp/cmds /pico/src/cmds
WORKDIR /pico/src/build

ARG BUILD_TYPE=Debug
ARG LOG_LEVEL=INFO
RUN cmake -DCMAKE_BUILD_TYPE=${BUILD_TYPE} -DLOG_LEVEL=${LOG_LEVEL} .. && make -j4

CMD [ "/bin/bash", "-c", "echo 'build artifacts are located in /pico/src/build/' && sleep infinity" ]
