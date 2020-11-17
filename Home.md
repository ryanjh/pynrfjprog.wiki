Welcome to the pynrfjprog wiki!

docker build --tag pynrfjprog https://github.com/ryanjh/pynrfjprog.git#remote_server

# pylink
docker run -it --rm pynrfjprog
* pylink erase -t swd -d NRF52840_XXAA -i 192.168.0.12:19020
* python3 /root/pylink/test_pylink.py

# pynrfjprog
docker run -it --rm pynrfjprog python3 test_jlink.py 192.168.0.12 19020 (JLink / libjlinkarm.so)

docker run -it --rm pynrfjprog (pynrfjprog LowLevel / libnrfjprogdll.so)
docker cp libjlinkarm_nrf52_nrfjprogdll.so 30e428585e89:/root/pynrfjprog/pynrfjprog/lib_x64/
docker cp libnrfjprogdll.so 30e428585e89:/root/pynrfjprog/pynrfjprog/lib_x64/
pynrfjprog> python3 test.py 192.168.0.12 19020

***

SEGGER J-LINK Remote Server V6.62a
* ./JLinkRemoteServer.exe