Welcome to the `energi3-docker-compose` wiki!

# Troubleshooting

General troubleshooting is described in the official [Energi documentation](https://docs.energi.software/en/core-node-troubleshoot).
This document contains adjusted instructions for use with containerised Energi core nodes.

## Apply preimages

Official Energi documentation: [Apply Preimages](https://docs.energi.software/en/core-node-troubleshoot#preimage).

Steps to apply preimages for Energi Core Node container:

- stop the Energi core node container:
  `docker-compose stop`;
- create temporary container and apply preimages in it:
  - run a temporary core container with overriden entrypoint:
    `docker-compose run --entrypoint /bin/sh --rm core`;
  - download preimages:
      `wget https://s3-us-west-2.amazonaws.com/download.energi.software/releases/chaindata/mainnet/preimages.rlp`;
  - import preimages:
    `energi3 import-preimages preimages.rlp`;
  - exit from the container console:
    `exit`;
- start the Energi Core Node container:
  `docker-compose strart`.

## Bootstrap chaindata

Official Energi documentation: [Bootstrap Chaindata](https://docs.energi.software/en/core-node-troubleshoot#bootstrap).

Steps to bootstrap chaindata for Energi Core Node container:

- stop the Energi core node container:
  `docker-compose stop`;
- bootstrap chaindata:
  - run a temporary core container with overriden entrypoint:
    `docker-compose run --entrypoint /bin/sh --rm core`;
  - remove old chainstore data:
    `energi3 removedb`;
  - download and install chaindata (this will take a while and will be run in memory):
    `curl -s https://s3-us-west-2.amazonaws.com/download.energi.software/releases/chaindata/mainnet/gen3-chaindata.tar.gz | tar xvz`;
- start the Energi Core Node container:
  `docker-compose start`.
