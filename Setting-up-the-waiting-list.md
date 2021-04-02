## Steps: 

**Requirements:**

- pc-waiting-list-integration plugin
- MKL Flip plugin: https://github.com/marcusig/mkl-flip

## Steps: 

1. Create the Contact Form 7
1. Create a page to hold the Waiting list information 
1. Set the custom field "switch" to `enable-out-of-stock`
1. Add the Waiting list shortcode to the DroptTop’s page

### 1 - Create the Contact Form 7 

- Create the form with the fields you need, and the integration with Flamingo
- Add the following 2 fields to the form: 

```
[hidden wl_pc_config]
[hidden wl_pc_product_id value "404"]
```

- Replace `404` by the product ID
- Save the form

### 2 - Create a page to hold the Waiting list information 

All the waiting list will be held in a single page, which you can set as private. The content will be fetched using a shortcode.

Example of the page: 

![image](https://user-images.githubusercontent.com/11990914/113423811-6f509f00-93cf-11eb-9748-3b55c065badc.png)

The "important" parts in the page are the 3 shortcodes: 
- The contact form shortcode
- The counter shortcode: `[pas_waitlist_counter product_id="404"]` - replace 404 by the product ID 
- The countdown shortcode: `[mkl_flip type="countdown" date="2021-04-15"]` - Change the "date" parameter to your release date

### 3 - Set the custom field "switch" to `enable-out-of-stock`

In the droptop page, add a custom field called `enable-out-of-stock`:
![image](https://user-images.githubusercontent.com/11990914/113424457-79bf6880-93d0-11eb-8b9d-c67029741d55.png)

Setting it to 1 will enable the waiting list. Emptying it or setting it to 0 will disable it and show the add-to-cart button.

### 4 - Add the Waiting list shortcode to the DroptTop’s page

After the configurator's shortcode (or where you want), add the shortcode `[pas_waitlist_content page_id=842 product_id=404]`. 

- Replace 842 by the ID of the page created in step 2.
- Replace 404 by the ID of the DropTop product.
