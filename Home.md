Welcome to the pynrfjprog wiki!

docker build --tag pynrfjprog https://github.com/ryanjh/pynrfjprog.git#remote_server

# pylink
docker run -it --rm pynrfjprog bash
* pylink erase -t swd -d NRF52840_XXAA -i 192.168.0.12:19020
* python3 /root/pylink/test_pylink.py

# pynrfjprog
docker run -it --rm pynrfjprog python3 test_jlink.py 192.168.0.12 19020 (JLink / libjlinkarm.so)

docker run -it --rm pynrfjprog python3 test.py 192.168.0.12 19020 (pynrfjprog LowLevel / libnrfjprogdll.so)


***

SEGGER J-LINK Remote Server V6.62a
* ./JLinkRemoteServer.exe