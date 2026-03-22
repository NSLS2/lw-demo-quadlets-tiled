# Use podman-systemd quadlets to run a web service

Run a Tiled server as a systemd service, generated from podman quadlets.

## Instructions

1. Start a Horizon VDI session using the "N2SN Linux Desktop".

    <https://vdi.nsls2.bnl.gov>
   
2. Clone this repository into your $HOME directory. Store the directory path.

    ```shell
    [pshafer@vdi-10-65-31-190 ~]$ git clone https://github.com/NSLS2/lw-demo-quadlets-tiled
    [pshafer@vdi-10-65-31-190 ~]$ export DEMO_DIR="$(pwd)/lw-demo-quadlets-tiled"
    ```

3. Edit the 'tiled.yml' playbook in the repo directory: Replace the host inventory with one of your personal VMs.

    ```shell
    [pshafer@vdi-10-65-31-190 ~]$ vi "$DEMO_DIR/tiled-demo/tiled.yml"

    # or do this programatically
    [pshafer@vdi-10-65-31-190 ~]$ sed -i 's/hosts: my-personal-vm.nsls2.bnl.local/hosts: kyloren-vm1.nsls2.bnl.local/' "$DEMO_DIR/tiled-demo/tiled.yml"
    ```

4. SSH into a runansible host, change into the directory of you local ansible repo. Run the playbook from this demo repo.

    ```shell
    [pshafer@vdi-10-65-31-190 ~]$ ssh runansible1.nsls2.bnl.gov

    [pshafer@runansible1 ~]$ cd ~/ansible  # or wherever your copy of the NSLS2 ansible repo is located
    [pshafer@runansible1 ansible]$ ansible-playbook "$DEMO_DIR/tiled-demo/tiled.yml" -v
    ```

5. From your VDI terminal, start a SOCKS proxy to your personal VM.

    ```shell
    [pshafer@vdi-10-65-31-190 ~]$ ssh -N -D 9080 kyloren-vm1.nsls2.bnl.local
    ```

6. Open a web browser, configure its SOCKS proxy to use port 9080, and navigate to the URL below.

    Example: <http://127.0.0.1:8080?api_key=demo>

    -- OR -- test the service at the command line in another terminal.

    ```shell
    [pshafer@vdi-10-65-31-190 ~]$ curl --socks5 localhost:9080 http://127.0.0.1:8080?api_key=demo
    ```

---
This was created as a Learning Week demonstration, March 2026.
