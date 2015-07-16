### Steps to write new plugins: 
1. Move to configuration files location directory  
    ``cd /opt/ampli/cfg/mona/``
2. Add a new rule in ``rules.cfg`` file  
    ```bash
    vi rules.cfg  
    # e.g: test_status != True: test_event, test_write
    ```