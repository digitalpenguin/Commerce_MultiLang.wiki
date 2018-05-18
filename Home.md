# CommerceMultiLang
CommerceMultiLang is an extension module for the MODX premium extra **Commerce** by Modmore.
It adds multi-lingual products, a product variation system and an ExtJS powered Custom Manager Page (CMP) to manage it all.

![CommerceMultiLang Product Variations](https://github.com/digitalpenguin/CommerceMultiLang/blob/master/core/components/commercemultilang/docs/img/cml-variations.png)

## Getting Started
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

### Configuration

#### System Settings

*Both core `friendly_urls` and `use_alias_path` system settings need to be turned on!*

There is at the time of writing, only one system setting for CommerceMultiLang, and that is: `commercemultilang.default_lang`. This needs to be set to the language code that is the same as the `cultureKey` context setting on the context with your primary language.

