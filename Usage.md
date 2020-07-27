# Intro

The purpose of this document is to show a step by step guide on how to create a checkout form url and how that form is ingested and used wallet side. 

It is important to also understand the core premise of this system, in the simplest terms there are two APIs one allowing a user to upload a simple yaml file with the parameters they want the user to send them along with Nano/Banano coins and one that accepts the data payload generated from this form passing it on to the form owner to process via Email. 

# Making a form

To generate a checkout form a browser based application is provided at [nanocheckout.com](https://www.nanocheckout.com). Navigate there and click on "Sign in with Google": 

![](https://www.nanocheckout.com/docimages/sign_in.png)

Choose the Google account you want to receive emails for and proceed, you will be presented with a form to fill out to generate a checkout template: 

![](https://www.nanocheckout.com/docimages/form.png)

Simply fill out the destination/product details and drag any of the form values you want to use into the form area from the available elements. If you need a custom text input use the "Add Custom Element" button to create one for your input. For the example below we are using the LSIO Nano network, but pick the network that you want to accept payments for. 

![](https://www.nanocheckout.com/docimages/form2.png)

Now click on "Upload Form" and you will be shown your forms URL and a QR code you can embed in a website or share in any way you see fit: 

![](https://www.nanocheckout.com/docimages/uploaded.png)

Save this URL and this QR image if you need to as there is no history feature for this service. In this example the form created is at the endpoint: 

[https://www.nanocheckout.com/templates/6f45630b-15d6-411c-adca-fd067390de57](https://www.nanocheckout.com/templates/6f45630b-15d6-411c-adca-fd067390de57)

With the contents: 
```
product: My widget
productid: "123456"
price: "10"
destination: nano_1zxq3qikmtuz9gum8bwyyyyn14easwepdfjw9nuke6uf8m98rtmrczbth747
net: lsio
inputs:
  - type: email
    placeholder: user@email.com
    required: true
  - type: name
    placeholder: First and Last Name
    required: true
```

If this is your first form upload you will receive an Email to verify your Email address. Please click the link in the message to verify your email address before sharing your form. 

# Client using your form

Currently the only wallet supporting this checkout feature is [https://wallet.linuxserver.io](https://wallet.linuxserver.io), which is a multi network wallet supporting any Nano Node RPC server as a backend. The user will need to load up this wallet and enter their seed to use your checkout form. 

Given our example of the LSIO Nano network we will navigate to [https://wallet.linuxserver.io](https://wallet.linuxserver.io) and click on "Go To Node" hooking us into the LSIO network at [https://wallet.linuxserver.io/#/nano.linuxserver.io](https://wallet.linuxserver.io/#/nano.linuxserver.io) . From the Send menu in the wallet the user can either directly scan your generated QR or manually enter the URL under the checkout option: 

![](https://www.nanocheckout.com/docimages/load.png)

Once loaded they will be presented with a form to fill out: 

![](https://www.nanocheckout.com/docimages/loadedform.png)

When the user clicks send the coins will be sent to their destination and they will be given a receipt for their order which is the raw payload sent to the order API, IE in this example checkout: 

```
{"email":"dGVzdGVtYWlsQGRvbWFpbi5jb20=","name":"VGhlIExhbWVy","transactionhash":"AF2F2C39D89D6E2787B26C9064697CE4F373E755759FC6942F20841248FE63DF","net":"lsio","formurl":"https://www.nanocheckout.com/templates/6f45630b-15d6-411c-adca-fd067390de57"}
```

On your end you will receive an email with the order details: 

![](https://www.nanocheckout.com/docimages/emailorder.png)

This email is formatted to be machine readable, but is perfectly fine for manual processing of orders for a product or service. 

For an example of a bot used to ingest and push out these emails to other services check out: 

[https://github.com/linuxserver/docker-gmail-order-bot](https://github.com/linuxserver/docker-gmail-order-bot)