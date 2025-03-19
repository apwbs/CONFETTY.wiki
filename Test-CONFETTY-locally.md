This Wiki page contains the steps to test CONFETTY locally. All tests were executed on **Windows 11** using **Ubuntu** in WSL2.

Please ensure that you have completed the steps in the [**Requirements, Installation, and Preliminary Operations section**](https://github.com/apwbs/CONFETTY/wiki/Requirements,-installation-and-preliminary-operations) before proceeding with the tests.

## Overview

The CONFETTY Evaluation Tool runs a series of tests that analyze gas costs and execution times for various process configurations. The tests include:
- **X-ray tests** for the number of writing participants, message size, and process size.
- **Synthesis tests** including parallel split, parallel split & join, exclusive split, and exclusive split & join.
- A test with three state-of-the-art processes.

## 1. Start IPFS

Open **a Ubuntu WSL2 console** and run the following command.  
> **Important:** Update the `$path` variable with the absolute path to your CONFETTY folder. Leave this console open and idle; do not close it. 

```bash
sudo chmod 666 /var/run/docker.sock && \
docker ps -aq | xargs docker rm -f && \
docker run -it --name martsia_ethereum_container --network host -v \
$path/Confidentiality\ Manager:/MARTSIA-KoB-API 006be17f8d0c \
bash -c "python3 -m pip install flask && \
python3 -m pip install Flask_cors && \
cd /MARTSIA-KoB-API/sh_files && \
sh db_and_IPFS.sh; exec bash"
```



## Python Tests

The Python tests are executed from PowerShell. Inside the `\CONFETTY\Evaluation Tool` folder, the `test_Auto.py` script will:
- Generate the required JSON test inputs.
- Start the confidentiality API.
- Execute each test case 5 times.
- Create two Excel files in the `table_Output` folder:
  - `costs.xlsx` for gas cost measurements.
  - `timings.xlsx` for execution time measurements.

### Test Cases

1. **Number of Writing Participants X-ray Test (2 to 10 participants):**

   ```bash
   python test_Auto.py -t1
   ```

2. **Message Size Dimension X-ray Test (x1 to x9):**

   ```bash
   python test_Auto.py -t2
   ```

3. **Process Size Dimension X-ray Test (x1 to x10):**

   ```bash
   python test_Auto.py -t3
   ```

4. **Parallel Split Synth Test (x1 to x10):**

   ```bash
   python test_Auto.py -t4
   ```

5. **Parallel Split and Join Synth Test (x1 to x10):**

   ```bash
   python test_Auto.py -t5
   ```

6. **Exclusive Split Synth Test (x1 to x10):**

   ```bash
   python test_Auto.py -t6
   ```

7. **Exclusive Split and Join Synth Test (x1 to x10):**

   ```bash
   python test_Auto.py -t7
   ```

8. **Three State-of-the-Art Processes Test:**

   ```bash
   python test_Auto.py -t8
   ```

9. **Default Execution:**

   Without any `-t` input, the script will execute 5 times the default X-ray Test:

   ```bash
   python test_Auto.py
   ```

10. **Execute All Tests Together:**

    Run the following command to execute all tests sequentially.  
    **Note:** This process will take approximately **3 hours** (i7-13700h, 32 GB RAM).

    ```bash
    python test_Auto.py; python test_Auto.py -t1; python test_Auto.py -t2; python test_Auto.py -t3; python test_Auto.py -t4; python test_Auto.py -t5; python test_Auto.py -t6; python test_Auto.py -t7; python test_Auto.py -t8
    ```

> **Note:** After executing the scripts, PowerShell may crash.

## Troubleshooting

- **Ganache Performance Issues:**  
  If you experience performance degradation in Ganache, ensure that logs are being directed to the specified file (`Ganache_Temp_Logs`, [**Requirements, Installation, and Preliminary Operations section**](https://github.com/apwbs/CONFETTY/wiki/Requirements,-installation-and-preliminary-operations)).

- **Docker Container Issues:**  
  Verify that the volume mapping for the CONFETTY folder is correct in the Docker command.
