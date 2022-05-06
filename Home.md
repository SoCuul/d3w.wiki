# Welcome to the DewSite hub.

Flavour strings might seem a bit confusing at first, but they're designed to be super simple. With this wiki and new tech coming soon, it should be much easier to work with them. PLEASE read this if you are an Identifier. If you have any additional questions or concerns after reading this, please ping Tartt or SoCuul in Dewnicorn Drinker Discord.

## How to Read Flavour Strings

Normal flavour strings have 2-3 different sections separated by periods.

The first section is always the brand name. 

When there are 2 sections, the second section is a flavor name. Otherwise, the second section is an abbreviated version of the "lineup" the drink is part of, if it is in one -- this is the _lineup code_. The third section, then, is the flavor name.

### EXAMPLES

`mtndew.code_red` is simple enough. With two sections, the second one is the flavor name under no lineup. So this is a mainline flavor called Code Red in the brand of MTN DEW.

`starbucks.ds_es.espresso_salted_caramel_cream` has a little more to unpack. This is a flavor called Espresso Salted Caramel Cream (or something close to it) in a lineup called `ds_es` in the Starbucks brand. By looking at the glossary, you'll see that `ds_es` refers to Doubleshot Espresso.

That should be pretty much it. It's really basic!

## Tips and Tricks

### Efficient Searching

The DewSite's search box is pretty versatile. Say you're identifying a bottle of Lipton Diet Green Tea Mixed Berry. You can simply type `dgt` (diet green tea) and it should minimize your results to, like, two. Same with flavors with original Pepsi: just type `og` and that'll minimize your results big-time. (Only some brands will do this with their flagship products... more in FAQ.)

Also! Keep on eye on the UPC -- if it changes while you're repeating a string multiple times, make sure to take a good look at the render to make sure it's the same thing. You don't want to assign the wrong string to something. But if you do by accident, just click the "Undo Submit" button and submit a new string.

### _**What the Fuck Is This Render How Do I Identify It Is There Even a String For It**_

If you are confused as to how something is identified, don't stress -- just assign it `review` and someone else higher up will take care of it. Better safe than sorry.

# FAQs (I think)

It's fairly important that people understand why this system is designed the way it is before making suggestions as to how to make it better. Please contact Tartt or SoCuul if you have any questions that aren't in this FAQ and it may be added here.

## What should I do if there's no way to identify the product name?

You can use the main DewSite with the UPC search function to find all renders under any upc. Browse through them to see if you can find an easily-identifiable one, otherwise identify it as `other`.

### How do you determine the string for a brand's flagship product?

Most of the time, especially for unique beverages like MTN DEW and Pepsi, the flagship product is `og` while drinks like Bubly, Brisk, Lipton, etc. don't really have "flagship" products without names. A big exception is Sierra Mist, which technically does have a flagship product, but it's `sierramist.lemon_lime` solely because the flavor tagline is advertised like its variant, Cranberry Splash, is.

### How are lineup codes determined?

Lineups with one short word like "Diet" remain as-is. **Example:** `mtndew.diet.og` is original _Diet Mountain Dew_. Yes, this is a special case.

Lineups with one long word like "Frappuccino" get shortened to a few key letters. **Example:** `starbucks.fr.dark_chocolate_mocha` is _Starbucks Frappuccino Dark Chocolate Mocha_. (Damn that sounds good I should try that)

Lineups with multiple short words like "Iced Tea" get shortened to the first letter of each word. **Example:** `lipton.it.peach` is _Lipton Iced Tea Peach_.

Lineups with multiple long words like "Doubleshot Coffee Smoothie" get a sort of hybrid treatment between the last two cases described, but with underscores to separate key terms. **Example:** `starbucks.ds_cs.vanilla_honey` is Starbucks Doubleshot Coffee Smoothie Vanilla & Honey.

### Sample text

If you have any more questions, please ping Tartt or SoCuul in Dewnicorn Drinker Discord!