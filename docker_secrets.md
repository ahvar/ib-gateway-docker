# Docker Secrets

## Question

What are Docker secrets? Why use it instead of "plain env"?

## Answer

In this repo, Docker secrets are files mounted into the container and referenced through `*_FILE` environment variables such as `TWS_PASSWORD_FILE` or `SSH_PASSPHRASE_FILE`, instead of putting the secret value directly into an environment variable like `TWS_PASSWORD`.

Why prefer them over plain env here:

- They keep the sensitive value in a file path such as `/run/secrets/...` instead of placing the raw secret directly in the compose environment block.
- The startup scripts already support that pattern through `file_env`, which reads either `VAR` or `VAR_FILE`.
- The repo authors explicitly recommend using secrets for credentials when possible.

This does not make secrets magically safe in every environment, but in the repo’s design it is the cleaner credential path because the process can read the secret from a mounted file and the scripts can avoid hard-coding the value into the compose manifest.

## Evidence

- The README says credentials are ordinarily provided as environment variables during startup and that the host must protect them: [README.md](/Users/arthurvargas/dev/ib-gateway-docker/README.md#L515)
- The README then says that from certain versions onward it is possible to use Docker secrets, and that when a `_FILE` environment variable is defined, that file will be used to get credentials: [README.md](/Users/arthurvargas/dev/ib-gateway-docker/README.md#L518)
- The sample compose snippet shows `TWS_PASSWORD_FILE`, `SSH_PASSPHRASE_FILE`, and `VNC_SERVER_PASSWORD_FILE` pointing at `/run/secrets/...`: [README.md](/Users/arthurvargas/dev/ib-gateway-docker/README.md#L522)
- The helper function `file_env` implements this behavior by reading either `VAR` or `VAR_FILE` and treating them as mutually exclusive: [image-files/scripts/common.sh](/Users/arthurvargas/dev/ib-gateway-docker/image-files/scripts/common.sh#L41)
- The FAQ’s EC2 setup guidance recommends using Docker secrets instead of plain env if possible: [RESEARCH_FAQ.md](/Users/arthurvargas/dev/ib-gateway-docker/RESEARCH_FAQ.md#L119)
