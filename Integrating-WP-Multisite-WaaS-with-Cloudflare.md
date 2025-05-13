It's a pretty straightforward process.

# How to start?

You need to have WordPress network installed and the WP Multisite WaaS plugin installed.

Go to Multisite WaaS ==> Settings ==> Integrations ==> CloudFlare Integration ==> Configuration

![cloudflare step 01](https://github.com/user-attachments/assets/5bacb2bb-8aba-4f8b-bf25-cd05feb3b4c0)

You will be redirected to the next page for activation, then click on Activate

![cloudflare step 02](https://github.com/user-attachments/assets/a50aa60c-3a11-4bdc-bdf5-6bb5c1cc65e0)

The next page will explain the integration instructions, which are getting your domain API Zone ID and your domain API token, then you just need to click on Next button.

Now you will be redirected to the configuration screen that asks for the Zone ID and API Key

![cloudflare step 03](https://github.com/user-attachments/assets/e9f04a00-4a32-4450-838e-9e75b07d49d1)

Head to your Cloudflare account, choose your domain ==> click on Overview, on the right-hand side you will find Zone ID, copy it and save it somewhere, then click on Get API Token."Please note, you do not want to use the Account ID."

![cloudflare domain main page](https://github.com/user-attachments/assets/eb62a28c-9ed0-440b-a174-c501e2ec1a8d)

## Steps to get your domain API Token.

Click on Get API Token from the previous step, or visit [Cloudflare API Token](https://dash.cloudflare.com/profile/api-tokens), then click on Create Token

![cloudflare step 04](https://github.com/user-attachments/assets/9b60af14-4dbf-486e-a645-00fcc9e77c9d)

On the next screen: Edit zone DNS ==> click on Use Template

![cloudflare step 05](https://github.com/user-attachments/assets/bbdfaf6d-525a-4b9e-88b0-24c75f31b7ba)

Choose a name for your Token, then under "Permissions" ==> Zone ==> DNS ==> Make sure to select Edit.
Under "Zone Resources" ==> include ==> specific zone ==> select your domain name, then the last step click on Continue to summary button.

![cloudflare step 06](https://github.com/user-attachments/assets/991b3a16-1e5b-43dc-85e1-7fbdee9e2f26)

On the next screen, click on Create Token.

![cloudflare step 07](https://github.com/user-attachments/assets/a261ddc3-65e9-4b89-af1f-17bf43b7457a)

Now you will see your API Token. Please note that it will be shown this time only, and you must keep it somewhere; otherwise, you will need to repeat the whole process.

![cloudflare step 08](https://github.com/user-attachments/assets/5ee93f89-1eef-4423-8197-291c5788f212)

Now we have the API Zone ID and the domain API Token. Get back to your WordPress and paste the zone ID and API key in the fields 
and click on Add Manually button

![cloudflare step 09](https://github.com/user-attachments/assets/1536a9eb-61a0-4213-91c9-77cb6a9ae9ca)

On the next screen, you will get a piece of code. Insert this code on the wp-config.php file before this line /* That's all, stop editing! Happy publishing. */ then click on Test Integration button

![cloudflare step 10](https://github.com/user-attachments/assets/d3e723c3-209b-4646-84c6-d5cae33ef5ef)

If you set up everything correctly, you will get a success message, then click on Continue button

![cloudflare step 11](https://github.com/user-attachments/assets/4195cc92-82c8-4ef8-859c-7caa061a3243)

Congratulations! Now you have completed the integration with Cloudflare.

![cloudflare step 12](https://github.com/user-attachments/assets/a867aff2-f331-4b78-915d-dbd43cb63483)









