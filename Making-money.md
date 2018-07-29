### License

The entire fabricate machines project is published under an open license *([CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/))*. This means that you are free to do whatever you want with these files as long as your iterations on this work is published under a similar license.

### License fee
This also means that you are free to fabricate these machines commercially. In order to encourage further development, and to reward the work that has been done, we encourage a voluntary license fee of 2% to the core originator of the machine that you are fabbing. When you create a quote to a potential client, you simply add an extra 2% of the quoted amount. When you have successfully delivered and invoiced a machine, you notify the core originator of a machine and he or she will send you an invoice. Paypal transfers or similar is also possible.

If you are uncertain of who is the core originator of a machine, or have any other questions, the best place to ask is our [forum](https://github.com/fellesverkstedet/fabricatable-machines/issues).

We also encourage public discussion on how the 2% originators fee should be distributed on the [forum](https://github.com/fellesverkstedet/fabricatable-machines/issues).

Please note that we only encourage a 2% originators fee for commercial machines you make for clients. Not if you are making personal machines or machines for internal use in your own business.

In any case, don't feel shy to contribute back with pictures, new design files and feedback though.

You are responsible for safety and all other obligations when you fabricate a machine from files in this repo.

### How to find customers

Best thing start with is to build some skills and aura by fabbing some machines for yourself. It is great fun and an addictive sport! The longer you keep going, and the more you contribute back to the development in this reop, the more the word on the street will be out that you are a local machine making wizard in your community.

Hang out and spend time at your local fab lab, hackerspace or similar. Be generous with the know-how that you have absorbed, and pass it on when people in your local community asks for help and advice. Public workshops often gets visited by people looking to set up another public workshop or acquire new machines for their business. They often ask about which machines to get and how much they cost. This is the perfect opportunity to drop the word that it is also possible to commission a local machine, fabbed in a 21st century way, from you!

Make a website/blog. Use social media for what it is good for. Try neither to appear forcefully professional, nor to messy and casual. Show who you are, your passions and your motivations.

Don't forget that the type of fabricatable machines in this repo can not be be directly compared to ready-made commercial alternatives. By being open source and collaboratively developed, backing these machines means that your customer is also contributing to a "greater good". Equally important is that every part that a customer buys from you, is something they can fabricate themselves in the future. The are no artificial knowledge barriers to hacking and improving these machines.

Simply put; by being open, fabricatable and local, these machines get an aura of sexiness that distinguishes them from closed and traditionally mass manufactured machines.

You can also mention that most entry level machine fabricators are actually largely machine assemblers. They buy rails, drive systems, electronics and other components from other vendors and repackage it as a kit for you. So you can potential do them one up, and fabricate a larger percentage a machines for your client, and that right in your home town!

Don't forget that these machines are super easy to customize. This applies both to graphical pimping and functionality mods and expansions.

Try to focus on selling a service and experiences, more than a product. Maybe you can sell a machine building workshop instead of a finished machine?

### How to create a quote and negotiate a price
*(more coming soon)*
- everything takes longer than you think. be realistic when calculating expected labour hours
- set you hour rate, multiply this with expected hours
- add safety margin
- add a markup on the components and materials you buy
- keep commercial machine rental in mind if you dont have your own. remember consumables like milling bits
- electronics installation and wiring often takes longer than you think
- be precise about what is included in the price, and what not
- make your quote look pimp. you are asking your potential customers for their hard earned cash!
- it often good to send a brief email, with a pro looking .pdf attached
- tell a quick but good story in your quote. you want to tug on their heart stings with the delicious openness and fabricatability
- be realistic with delivery dates
- don't be afraid of breaking a large and complicated project into separate phases, invoices. maybe the client is willing to pay for an initial test to verify the potential of a custom machine before you go ahead and design and manufacture the whole thing?
- remember to mention that the machine you are quoting is a beta product under constant development. expectation management!
- be clear about what kind of performance can be expected *(precision, frequency of maintenance etc.)*. this can help cover your back when time comes to send you invoice and get paid
- when shit hits fan during manufacturing, communicate early, brief yet clearly with your client
- be prepared for low, or negative, profit margins on your first machines. it takes time build a business
- if the price is too high, offer a lower quality version for a lower amount. like a wooden frame instead an aluminum frame etc.
- if it a very though sell you can gamble and suggest a "no cure, less pay agreement".
- collaborate globally and manufacture locally

### Safety and liability

*In general please consider the safety implications of building a machine, where will it be put, who will have access to it, will they use it safely, what will happen if something goes wrong?*

When you deliver a machine or even parts of a machine commercially, you as a seller take on certain safety responsibilities as the product you sell need to fulfill the health, safety, and environmental protection standards that governs that type of product. This is true for all products and can not be easily waved away with an "on your own risk" type of warning. 

You as a seller needs to figure out which standards your product needs to adhere to and then make sure that it does! After you have done that you can declare that your product conforms to the applicable standards by putting a [CE-mark](https://en.wikipedia.org/wiki/CE_marking) on it. 

Many small business owners are intimidated by the CE-marking process and either hire someone else to do it to try to cower their backs or skip it entirely and hope for the best. 

The drawback about outsourcing the safety-work is that you as a machine developer does not do the risk-evaluations yourself and many easy safety design improvements might not happen since the work is done as a afterthought rather than being part of your development process.

### Open CE initiative! 

Since Fabricatable Machines is a open hardware project this opens up an interesting opportunity to handle the safety evaluations and design considerations publicly instead of treating it as a company secret. I hope that this will allow more people from different perspectives to contribute their views and I also believe that the resulting *"guide through the CE-djungle"* will be help many others since the rules and problems are the same for everyone. I suggest that we document the process of how do design safe machines openly, from a regulation novice perspective.

What is considered "safe enough" to be legal is a moving target an develops as time moves on. So this guide needs to be kept up to date as time moves on.

#### First case - Humphrey v3

As a first case I suggest we look at [Humphrey v3](https://github.com/fellesverkstedet/fabricatable-machines/tree/master/humphrey-large-format-cnc#humphrey---large-format-cnc-mill), a large size CNC milling machine sold as a kit to be assembled by untrained volunteers in a makerspace. It uses an AC 220V to 36V 10A DC power supply for all motors and electronics except for the spindle which is powered by a variable frequency drive with 800W AC at 220V . 

[Wikipedia on CE marking](https://en.wikipedia.org/wiki/CE_marking) is a good starting point (how isn't trying to sell us something) and the first step is:

#### Stage 1: Identify the applicable Directive(s)

[List of the directives](https://en.wikipedia.org/wiki/List_of_European_Union_directives)

Directives that apply to Humphrey v3

* [EU Machine directive](https://ec.europa.eu/growth/sectors/mechanical-engineering/machinery_en) This will be the big one.
* [Low voltage directive](https://en.wikipedia.org/wiki/Low_Voltage_Directive) Covers products using between 50-1000V AC and between 75-1500 DC. The power supply, VFD and spindle are inside those ranges.
* [Energy-Related Products (ErP) Directive](https://www.tuv-sud.com/activity/product-certification/ce-marking/energy-related-products-erp-directive) It uses electricity. Duh.


[Find which directive that applies - Wizard](https://www.marcado-ce.com/en/what-directive-apply-to-my-product.html)

Additional directives that may apply to Humphrey v3 according to the above wizard:
* Electromagnetic Compatibility (EMC)
* Restriction of Hazardous Substances in electrical and household appliances (ROHS)
* Indication of energy and other resources by energy-related products by labeling and standard product information (ErP)
* Ecodesign requirements for energy-related products (ErP) 

#### Notes
The PDF-documents containing the directives themselves do cost money to access so they can't be shared here but referencing them publicly should not be a problem. 

Alternative to wikipedia [CE marking flowchart](https://www.conformance.co.uk/images/Flow_charts/process-flowchart-corp.jpg) from [here](https://www.conformance.co.uk/ce-marking-for-products/ce-marking-basic-information#what-does-ce-marking-involve)

### Machine rental at public workshops *(Fab Labs, hackerspaces etc.)*
*(coming soon)*