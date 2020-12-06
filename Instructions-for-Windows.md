1. If you don't already have Docker installed, download and install Docker Desktop for Windows from here: [Docker Desktop](https://www.docker.com/products/docker-desktop)

2. If you don't already have Git installed, download and install Git for Windows from here: [Git Downloads](https://git-scm.com/downloads)

3. If you plan on running an SMTP server on Windows, install an SMTP server such as this popular one from Docker Hub: [turgon37/smtp-relay](https://hub.docker.com/r/turgon37/smtp-relay)

    _Note: This step is not required if you only plan on using Discord, Slack, etc._

4. Open Windows PowerShell and adjust the execution policy to allow PowerShell scripts to run:

   ```
   PS C:\dev> Set-ExecutionPolicy -ExecutionPolicy Unrestricted -Scope Process
   ```

   The command above sets the execution policy to unrestricted only for the current PowerShell session. A more permanent version of the above would be:

   ```
   PS C:\dev> Set-ExecutionPolicy -ExecutionPolicy Unrestricted -Scope CurrentUser
   ```

   If you are interested, you can read more about execution policies here: [Microsoft Docs](https://docs.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_execution_policies)

5. Clone this repository and pull the latest image from [Docker Hub](https://hub.docker.com/r/ericjmarti/inventory-hunter):

    ```
    PS C:\dev> git clone https://github.com/EricJMarti/inventory-hunter

    PS C:\dev> cd inventory-hunter

    PS C:\dev\inventory-hunter> docker pull ericjmarti/inventory-hunter:latest
    ```

6. Create your own configuration file based on one of the provided examples:

    - [Amazon RTX 3080 config](config/amazon_rtx_3080.yaml)
    - [Best Buy RTX 3060 Ti config](config/bestbuy_rtx_3060_ti.yaml)
    - [B&H Photo Video RTX 3070 config](config/bhphoto_rtx_3070.yaml)
    - [Micro Center RTX 3070 config](config/microcenter_rtx_3070.yaml)
    - [Newegg RTX 3070 config](config/newegg_rtx_3070.yaml)

7. Start the Docker container using the provided `docker_run.ps1` script, specifying the required arguments.

    If using Discord or Slack, the format of your command will look like this:

    ```
    .\docker_run.ps1 -Config <config_file> -Alerter <discord_or_slack> -Webhook <webhook_url>

    # Discord example:
    PS C:\dev\inventory-hunter> .\docker_run.ps1 -Config .\config\newegg_rtx_3070.yaml -Alerter discord -Webhook https://discord.com/api/webhooks/...
    ```

    If using an SMTP relay, the format of your command will look like this:

    ```
    .\docker_run.ps1 -Config <config_file> -Email <email_address> -Relay <relay_ip_address>

    # SMTP example:
    PS C:\dev\inventory-hunter> .\docker_run.ps1 -Config .\config\newegg_rtx_3070.yaml -Email myemail@email.com -Relay 127.0.0.1
    ```

    Note: If you get an error saying `docker_run.ps1 cannot be loaded because running scripts is disabled on this system`, please see step 4.