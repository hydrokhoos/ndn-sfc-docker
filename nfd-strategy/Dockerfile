FROM hydrokhoos/ndn-all:202604291515@sha256:6b64d05e5e2e2440453235b7045746120599b4a11b1290d7b3d24d95c0dc581f

COPY nfd-strategy/strategies/least-pending-interests-strategy.hpp /NFD/daemon/fw/
COPY nfd-strategy/strategies/least-pending-interests-strategy.cpp /NFD/daemon/fw/
COPY nfd-strategy/strategies/remaining-chain-cost-strategy.hpp /NFD/daemon/fw/
COPY nfd-strategy/strategies/remaining-chain-cost-strategy.cpp /NFD/daemon/fw/

RUN cd /NFD \
    && ./waf configure \
    && ./waf build -j2 \
    && ./waf install
