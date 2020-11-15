
Before installing CommerceMultiLang there is a bit of preparation work that's needed first.

### Dependencies

The following MODX packages need to be installed and configured first:
- Commerce [https://www.modmore.com/commerce/](https://www.modmore.com/commerce/)
- Babel [https://modx.com/extras/package/babel](https://modx.com/extras/package/babel)
- LangRouter [https://modx.com/extras/package/langrouter](https://modx.com/extras/package/langrouter)

**Note:** You are welcome to swap out LangRouter with another routing package, or use your own plugin and it will probably work fine, however LangRouter is the only one that has been tested.

Commerce needs to be installed via Modmore's repository while Babel and LangRouter can be installed via the general MODX respository that comes default with the MODX package manager.

### Installation

The CommerceMultiLang package has not been added to the MODX package manager yet but will be once it hits Beta. In the meantime you can download the package via github and install it from the local file.

Be sure your contexts are set up correctly as specified by the LangRouter docs: [http://jako.github.io/LangRouter/usage/](http://jako.github.io/LangRouter/usage/)

#### System Settings

*Both core `friendly_urls` and `use_alias_path` system settings need to be turned on!*

There is at the time of writing, only one system setting for CommerceMultiLang, and that is: 

`commercemultilang.default_lang`

This needs to be set to the language code that is the same as the `cultureKey` context setting on the context with your primary language.

For example, say you want to use three languages (English, German,French), you would have three contexts set up each with it's own `cultureKey` context setting set to the language code (en,de,fr). 

The `commercemultilang.default_lang` system setting should be set to the language your editor is most comfortable with out of those three. If it's English, set it to `en`.

The default language is what will be displayed in product grids and main windows in the MODX manager. The other languages will only be viewable/editable via the language tabs. on each window. This has no bearing on what your customers will see, it only affects the manager but it won't work without it.

#### Resources

There are five resources required by CommerceMultiLang *on each context* to work correctly. 
- **404 Error Page** - This is where a user ends up if the page/product they request doesn't exist. If this doesn't exist it can cause routing problems. Name it whatever you like, hide it from menus/tree if you like and make sure your context settings specify the resource id. (See more below)
- **Cart Page** - This is the resource used by Commerce for the shopping cart. 
- **Checkout Page** - This is the resource used by the Commerce checkout system.
- **Category Parent** - All category resources/pages will go under this resource. CommerceMultiLang won't be able to find categories that are not under this resource. Make sure you set the `commercemultilang.category_root_id` context setting to point at this resource id.
- **Product Detail Page** - This is a blank viewport resource that will be used by the system to load product details. Just like the error page, you can hide this from menus/tree if you want. You just need to make sure you set the `commercemultilang.product_detail_page` context setting to point at this resource id. (See in the next section).

While you can arrange these resources however you like in each resource (except make sure you don't put anything under the category parent resource besides other categories), it is recommended to arrange them like shown in this image:

[![CommerceMultiLang Context Settings](https://github.com/digitalpenguin/CommerceMultiLang/blob/master/core/components/commerce_multilang/docs/img/resources.png "Click to zoom in!")](https://raw.githubusercontent.com/digitalpenguin/CommerceMultiLang/master/core/components/commerce_multilang/docs/img/resources.png)

You can see we have a **Shop** resource which under it has the Categories parent, the Cart and the Checkout. There are also some categories added under the categories parent as an example.

#### Context Settings

Each of your contexts need some context settings in addition to the settings used by LangRouter. To access these, right-click on the context header and click *Edit context* and then click the *Context Settings* tab.

Here's an example of the settings required. This are the settings for an English context:

[![CommerceMultiLang Context Settings](https://github.com/digitalpenguin/CommerceMultiLang/blob/master/core/components/commerce_multilang/docs/img/context-settings.png "Click to zoom in!")](https://raw.githubusercontent.com/digitalpenguin/CommerceMultiLang/master/core/components/commerce_multilang/docs/img/context-settings.png)

Now lets look at each of these settings in turn. All are important.

***LangRouter Settings***

- `base_url` : `/` - This shouldn't be changed unless you are doing something custom with URLs.
- `error_page` : `7` - Change this to whatever your 404 "Page not found" resource is on this context. The number represents the resource id.
- `site_start` : `6` - Change to whatever your home/index page is for this context. The number is the resource id.
- `site_url` : `{url_scheme}{http_host}{base_url}{cultureKey}/` - Don't change this unless you're doing something custom.
- `cultureKey` : `en` - This setting is used to match the context with a specific language. As this is the English context, we're setting it to *en*.

***Commerce Settings***

- `commerce.cart_resource` : `15` - This is the resource id of the Commerce shopping cart.
- `commerce.checkout_resource` : `16` - This is the resource id of the Commerce checkout system.

***CommerceMultiLang Settings***

- `commercemultilang.category_root_id` : `17` - Change this to be the resource id of top-most category for this context. CommerceMultiLang will assume all categories are children of this resource. 
- `commercemultilang.product_detail_page` : `4` - This is the resource id of the product detail page for this context. Only one resource is required as plugins and snippets will load appropriate product data into it automatically.

