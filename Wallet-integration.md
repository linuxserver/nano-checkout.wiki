# Intro

The purpose of this document is to show wallet developers how they can integrate this checkout service into their wallet.

# Workflow

The steps to checking out with this backend are as follows: 

1. Wallet ingests a yaml file from nanocheckout.com and renders in a form with the inputs requested along with the destination and amount.
2. After the user fills out the required inputs they click send like any normal transaction. 
3. The Wallet converts those inputs into a JSON payload with base64 encoded user input.
4. The Wallet shasums the payload and adds that shasum as a metadata value for the transaction at [https://www.nanometadata.com/](https://www.nanometadata.com/).
5. With metadata set and the transaction complete the Wallet sends the payload with the transaction details to https://api.nanocheckout.com/order.
6. Given the response from the API for the order the user should be presented with a prompt to download their receipt with the order id and their payload as the contents. (If something goes wrong the person ingesting the order can shasum this payload and verify it was in fact sent by the user by checking the sum in the metadata set for the transaction) 

# Code

Admittedly, this type of system is not as simple as calling on an external service and letting them handle everything. The wallet needs to style the forms used for input and process all the input fields in order to send out a sane order for this system to ingest.

In this document we will be going over how this is achieved with Javascript/VueJS as used with the LSIO Nano wallet, but the same ideas can be applied to any codebase. 

## YAML Ingestion

In order to properly render a form on the Wallet side there are pre-sets to keep in mind these have unique input types: 

* Email - This form input should have basic regexp to ensure it is actually a valid email address
* Name - Basic text input form
* Address - This is the more complex one where a single input type is used to render in many different inputs
* Custom - This is a user customizable text input form

### Email

The html/javascript can be seen below for an email form: 
```
          <div v-if="element.type === 'email'">
            <label for="email">Email:</label>
            <input data-regexp="^\w+([\.-]?\w+)*@\w+([\.-]?\w+)*(\.\w{2,3})+$" data-error="Please Enter Valid Email" type="text" id="email" name="email" class="checkout" :Placeholder="element.placeholder" :required="element.required">
          </div>
```

### Name

The html/javascript can be seen below for a name form:
```
          <div v-if="element.type === 'name'">
            <label for="name">Name:</label>
            <input type="text" id="name" name="name" class="checkout" :Placeholder="element.placeholder" :required="element.required">
          </div>
```

### Address

The html/javascript can be seen below for an address form:
```
          <div v-if="element.type === 'address'">
            <label for="address1">Address:</label>
            <input type="text" id="address1" name="address1" class="checkout" placeholder="Street Address" :required="element.required">
            <label for="address2">Address 2:</label>
            <input type="text" id="address2" name="address2" class="checkout" placeholder="Apt or Box #" :required="false">
            <label for="country">Country:</label>
            <country-select v-model="country" id="country" name="country" :country="country" topCountry="US" class="checkout"/>
            <label for="region">Region:</label>
            <region-select v-model="region" id="region" name="region" :country="country" :region="region" class="checkout"/>
            <label for="city">City:</label>
            <input type="text" id="city" name="city" class="checkout" placeholder="Local City" :required="element.required">
            <label for="zip">Postal Code:</label>
            <input type="text" id="zip" name="zip" class="checkout" placeholder="Local Postal Code" :required="element.required">
          </div>
```

Here we are using `vue-country-region-select` to provide dropdowns for country and region. 

### Custom

The html/javascript can be seen below for an address form:
```
          <div v-if="element.type === 'custom'">
            <label :for="element.name">{{ element.label }}:</label>
            <input type="text" :id="element.name" :name="element.name" class="checkout" :placeholder="element.placeholder" :required="element.required">
          </div>
```

## Metadata signing

The form fields should be all grabbed, user input converted to base64 to be json compatible, and the resulting full payload shasummed. This resulting shasum is then signed against the users private key to be set at https://www.nanometadata.com/ . 

Code overview: 
```


        for (let input of inputs) {
          if (!input.value && input.required) {
            this.inputrequired(this)
            return false
          } else if (input.dataset.regexp && input.dataset.error) {
            let re = new RegExp(input.dataset.regexp)
            if (!re.test(input.value)) {
              this.$notify({
                title: 'Error',
                text: input.dataset.error,
                type: 'error'
              })
              this.loading = false
              return false
            }
          }
          this.payload[input.name] = btoa(input.value)

    async setmetadata (hex,transhash,privatekey,net) {
      const hash = blake2sHex(transhash + hex).toUpperCase()
      const pubkey = NanoCurrency.derivePublicKey(privatekey)
      const sig = NanoCurrency.signBlock({ hash: hash, secretKey: privatekey })
      const params = 'trans=' + transhash + '&data=' + hex + '&pub=' + pubkey + '&sig=' + sig + '&net=' + net
      const apiurl = 'https://api.nanometadata.com/metadata?' + params
      const response = await fetch(apiurl)
      const apires = await response.text()
      return {response: response,apires: apires}
    }

    async sum (buffer) {
      const hashBuffer = await crypto.subtle.digest('SHA-256', buffer)
      const hashArray = Array.from(new Uint8Array(hashBuffer))
      const hashHex = hashArray.map(b => ('00' + b.toString(16)).slice(-2)).join('')
      return hashHex
    }

          this.payload['transactionhash'] = sendres.hash
          this.payload['net'] = this.net
          this.payload['formurl'] = this.formurl
          const payloadstring = JSON.stringify(this.payload)
          this.payloadhash = await this.sum(Buffer.from(payloadstring, 'utf8'))
          const { response, apires } = await this.setmetadata(this.payloadhash,sendres.hash,this.$store.state.app.privatekey,this.net)
          if (response.ok) {
            this.$notify({
              title: 'Transaction signed',
              text: 'Transaction has been signed at nanometadata.com',
              type: 'success'
            })
            console.log(payloadstring)
          } else {
            this.$notify({
              title: 'Cannot sign transaction',
              text: apires,
              type: 'error'
            })
          }

```

Here we are consuming all the inputs and appending the `transactionhash`, `net`, `formurl` to the payload object. With this object we create a sha256sum of it and send it off to https://api.nanometadata.com/metadata api. 

## Sending a finalized order

Once the transaction is sent and we have signed public metadata as a hash of the payload we plan to send to nanocheckout.com we can send this order to the `order` api to be emailed off to it's destination: 

```
    checkoutapi: 'https://api.nanocheckout.com/order',

          var Init = { method:'POST',body: payloadstring}
          var orderes = await fetch(this.checkoutapi + '?trans=' + sendres.hash,Init)
          var orderdata = await orderes.json()
          const filename = orderdata.message + '.txt'
          var blob = new Blob([payloadstring], {type: 'text/plain'});
          if(window.navigator.msSaveOrOpenBlob) {
            window.navigator.msSaveBlob(blob, filename);
          }
          else{
            var elem = window.document.createElement('a');
            elem.href = window.URL.createObjectURL(blob);
            elem.download = filename;        
            document.body.appendChild(elem);
            elem.click();        
            document.body.removeChild(elem);
          }
        }
```

We also present the order as a receipt file for the user. This is optional, but will make it easier for them to verify their order with the third party consuming them in case of a problem. 