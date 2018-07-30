### Safety and liability

*In general please consider the safety implications of building a machine regardless if it is a commercial or hobby project. Some basic questions to ask yourself: Where will it be put, who will have access to it, will they use it safely, what will happen if something goes wrong?*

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