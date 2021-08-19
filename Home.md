Welcome to the test_application wiki!
# Test Application (Zephyr RTOS Based for NRF5340 Board)
## Description
    Just an Basic Console application which can Echo the Characters
## How to Use it
    1. Place the test_app folder inside "zephyr\samples"
    2. west build -b nrf5340dk_nrf5340_cpuapp samples\testapp -d .\testapp -p
    3. west flash -d .\testapp
## how to validate the Test Application works fine
    Open the COM Port in Putty and try to type the characters, this will echo back the typed characters
  Note : Remember to close the Putty. otherwise the Framework unable to connect and it fails.

# Generic Test FrameWork
## Precondition

    NRF5340 board has to be flashed with the UART Application. (Details given in "Test Application")
    
## How to Run the test

    python .\Testcase\connect.py

## Sample Output

C:\......\GenericTestFramework>python .\Testcase\connect.py

Connect Test Case Execution

Send Advertise Command

Confirm/Response Advertise is received by NRF Board

Received the ADVERTISE Message is : True


