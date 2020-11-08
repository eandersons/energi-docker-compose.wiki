Welcome to the `energi3-docker-compose` wiki!

# Troubleshooting

General troubleshooting is described in the official [Energi documentation](https://docs.energi.software/en/core-node-troubleshoot).
This document contains adjusted instructions for use with containerised Energi core nodes.

## Apply preimages

Official Energi documentation: [Apply Preimages](https://docs.energi.software/en/core-node-troubleshoot#preimage).

Steps to apply preimages in Energi core node container:

- stop the Energi core node container:
  `docker-compose down`;
- create temporary container and apply preimages in it:
  - run a temporary core container with overriden entrypoint:
    `docker-compose run --entrypoint /bin/sh --rm core`;
  - download preimages:
      `wget https://s3-us-west-2.amazonaws.com/download.energi.software/releases/chaindata/mainnet/preimages.rlp`;
  - import preimages:
    `energi3 import-preimages preimages.rlp`;
  - exit from the container console:
    `exit`;
- start the Energi core node container:
  `docker-compose up --detach`.
