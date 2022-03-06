<h2 align=center>Getting Started</h2>

- After you have used the script to successfully install the panel, you will need to navigate to the panel configuration page to complete the process, the most important part of the configuration process, is the pterodactyl API that is needed for this panel to function correctly.
You will need to enter the `URL` of the pterodactyl panel, and an `API` key.
- Below is an example of the `API` key, to be created.

#### Example
![1](https://user-images.githubusercontent.com/69549678/156925109-a30ed2a9-058f-4102-9b27-d2747d3e7245.png)

- It is important that you set all Read and Write permissions for this key, otherwise something may fail in the panel.
- Pay attention at times when you are prompted for an `URL`, by default the panel asks you to use `HTTPS` as an example, if you have not set up an SSL certificate for your domain and try to use `HTTPS` in any `URL`, you may have problems.
So if you are using a local `IP` or a domain without an `SSL` certificate, consider using something like this: `http://your-ip-or-domain`.
- If the `URL` and the `API` key are correct, the panel will be able to automatically load your admin user from the pterodactyl panel.


