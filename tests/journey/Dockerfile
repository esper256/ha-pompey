ARG POMPEY_IMAGE=localhost/pompey:foundation
FROM ghcr.io/home-assistant/base@sha256:5021aac8a4b7f2a1397e23a9749dfe9f736463ffa471df6b200216c68d530fe6 AS tools
RUN apk add --no-cache openssl py3-yaml shellcheck iputils
FROM ${POMPEY_IMAGE}
# Tools use their own loader/libraries. No shipped runtime library is upgraded.
COPY --from=tools / /test-tools
COPY tests /tests
COPY tools /tools
ENTRYPOINT ["python3", "-u", "/tests/journey/bootstrap.py"]
