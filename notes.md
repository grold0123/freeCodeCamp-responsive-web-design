
<h1>freeCodeCamp</h1>

##      Full Stack Curriculum
-   Learn the skills to become a full stack developer

###     Introduction to HTML
-   HTML represents the content and structure of a webpage

####    UNDESTANDING HTML ATTRIBUTES

#####   WHAT ROLE DOES HTML PLAY ON THE WEB?
-   HTML, which stands for HyperText Markup Language, is a markup language for creating web pages. 
-   When you visit a website and see content like paragraphs, headings, links, images, and videos; that's HTML.
-   Here is an example using HTML elements

        <h1>Main heading element</h1>
        <p>I am a paragraph element</p>
    
        <p>I love coding</p>

-   Both opening and closing tags are enclosed with <> like in this case <_element_> 
-   But with the closing tag prefixing / before the element
-   example

        <p>
            <!-- content goes here -->
        </p>
-   There are also elements with closing tags, named __void elements__.

        <img>

-   Here is an example of using the __img__  element with a __src__ attribute.

        <img 
            src="https://cdn.freecodecamp.org/curriculum/cat-photo-app/cats.jpg"
            alt="decriptions"
        />

-   The __src__ attribute in this case is used to specify the location for that image.
-   The __alt__ attribute is used to provide short, descriptive text for the images. 
-   The __alt__ attribute also is shown if for some reason the image in the src attribute is not available.

#####   WHAT ARE ATTRIBUTES, AND HOW DO THEY WORK?
An attribute is a value placed inside the opening tag of an HTML element. 
Attributes provide additional information about the element or specify how the element should behave.Here is basic syntax for an attribute:

        <element attribute="value"></element> 
The attribute name is followed by an equal sign (=) and a value in quotes. 
The value can be a string or a number, depending on the attribute.

The first example uses the __href__ and __target__ attributes. The __href__ attribute specifies the URL of a link and the __target__ attribute specifies where to open the link.

        <a 
            href="https://www.freecodecamp.org"
            target="_blank"
        >Visit freeCodeCamp</a>

Without the __href__ attribute, the link would not work because there would be no destination URL. So you must include this __href__ attribute to make the link functional. The __target__ attribute with a value of ___blank__ enables the link to open in a new browser tab.

Other common attributes are the __src__ and __alt__ or alternative, attribute - which is used to specify the source of an image and provide alternative descriptive descriptive text for the image.

        <img
            src="https://cdn.freecodecamp.org/curriculum/cat-photo-app/running-cats.jpg"
            alt="Two cats running in the dirt."
        />

Similar to the __href__ attribute, the __src__ attribute is required because it specifies the image file to be displayed. The __alt__ attribute is not required, but it is recommended for accessibility purposes. Accessibility means making sure that everyone, including those with disabilities, can use and understand things like websites, apps, and physical spaces. 

Some attributes are a little unique with their syntax like the __checked__ attribute.

        <input 
            type="checkbox"checked
        />

In the following example, we have an __input__ element with the __type__ attribute set to __checkbox__. Inputs are used to collect data from users, and the type attribute specifies the type of input. In this case, this input is a checkbox. 

The __checked__ attribute is used to specify that the checkbox should be checked by default. The __checked__ attribute does not require a value.
If it is present, the checkbox will be checked by default. If the attribute is not present, the checkbox will be checked by default. If the attribute is not present, the checkbox will be unchecked. This is known as a boolean attribute.

There are several common boolean attributes you will encounter in HTML, such as __disabled__, __readonly__, and __required__. These attributes are used to specify the state of an element, such as whether it is disabled, read-only, or required.

Here is an example of an __input__ element of type __text__ that is disabled by default

        <input type="text"disabled/>

HTML has many attributes that can be used to customize the behavior and appearance of elements on a webpage.

#####   LAB: Pet Adoption Page
Sally, a pet adoption store owner, has build her first web page but there are some issues. 

Your job is to fix all of the errors so Sally can continue building her page.

__Objective:__ Fullfill the user stories below and get all the tests to pass to complete the lab.

__User Stories:__

1.  Sally wants to use an image of some cats but is it not displaying correctly. You will need to fix the following in the __img__  element:
    -   Replace the __href__ attribute with the correct attribute for the image source.
    -   Replace the __att__ attribute with the correct attribute representing short, descriptive text for images.
    -   Remove the __</img>__ closing tag because __img__ elements are void elements and don't have closing tags.

2.  Sally wants to use some links to direct users to the dog and cat pages. But the links are not working correctly. You will need to fix the following in the __a__ elements:
    -   Replace both __src__ attributes with the correct attributes used to specify URLs.
    

            <h1>Welcome XYZ Pet Adoption!</h1>
            <p>Consider adopting a pet today. We have cats, dogs, rabbits and more.</p>

            <h2>See our cats!</h2>
            <img 
                src="https://cdn.freecodecamp.org/curriculum/cat-photo-app/cats.jpg" 
                alt="Two tabby kittens sleeping together on a couch."
            />

            <h2>Adopt a cat!</h2>
            <a 
                href="https://www.google.com/search?client=firefox-b-lm&hs=mLd9&sca_esv=34fb7e70802b3bda&sxsrf=AE3TifPL2sVzkwfFIxf8f22XT0e_7-BBaw:1765591801583&udm=2&fbs=AIIjpHxU7SXXniUZfeShr2fp4giZ1Y6MJ25_tmWITc7uy4KIeoJTKjrFjVxydQWqI2NcOhZVmrJB8DQUK5IzxA2fZbQFrCfZ7DsBw9Vv9Qkv56j2AGVu_DjhVwRX9d8zm7PgfypLdoEosBfQudLdozIUQPiIyRhZKn-Fza1oXKnrO-YEA-NmnwQRPEuXBreFLzjhPnaS2hONxu7iU0sqxzuEH9JHtFPiAA&q=cats&sa=X&ved=2ahUKEwjmi5uBvrmRAxVes1YBHcYmAwwQtKgLegQIEhAB&biw=1547&bih=745&dpr=1"
                target="_blank"
            >Visit cats page</a>

            <h2>Adopt a dog!</h2>
            <a 
                href="https://www.google.com/search?q=dogs&client=firefox-b-lm&hs=80xo&sca_esv=34fb7e70802b3bda&udm=2&biw=1547&bih=745&sxsrf=AE3TifN71gm2w8FtUi6NqwZohO23bv5HtQ%3A1765591859741&ei=M8s8adH_LPDO2roPt_TZwAc&ved=0ahUKEwiR5ficvrmRAxVwp1YBHTd6FngQ4dUDCBI&uact=5&oq=dogs&gs_lp=Egtnd3Mtd2l6LWltZyIEZG9nczIQEAAYgAQYsQMYQxiDARiKBTIKEAAYgAQYQxiKBTIKEAAYgAQYQxiKBTIKEAAYgAQYQxiKBTIKEAAYgAQYQxiKBTINEAAYgAQYsQMYQxiKBTIKEAAYgAQYQxiKBTIKEAAYgAQYQxiKBTIKEAAYgAQYQxiKBTIKEAAYgAQYQxiKBUiGB1AAWMAFcAB4AJABAJgBhgGgAYkDqgEDMi4yuAEDyAEA-AEBmAIEoAKmA8ICBxAjGCcYyQLCAggQABiABBixA8ICCxAAGIAEGLEDGIMBwgIOEAAYgAQYsQMYgwEYigWYAwCSBwMyLjKgB_EXsgcDMi4yuAemA8IHBTItMy4xyAcXgAgA&sclient=gws-wiz-img"
                target="_blank"
            >Visit dogs page</a>



####    UNDERSTANDING THE HTML BOILERPLATE

#####   WHAT IS THE ROLE OF THE LINK ELEMENT, AND HOW CAN IT BE USED TO LINK TO EXTERNAL STYLESHEETS?
The __link__ element is used to link to external resources like stylesheets and site icons. Here is the basic syntax for using the __link__ element for an external CSS file:

        <link rel="stylesheet"href="./styles.css"/>

The __rel__ attribute is used to specify the relationship between the linked resource and the HTML document. In this situation, we need to specfy that this linked resource is a stylesheet.

It is considered best practive to separate your HTML and CSS in different files. Developers will use the __link__ element for their external CSS file instead of writing everything in the HTML document.

The __href__ attribute is used to specify the location of the URL for the external resource.

The __dot__ followed by a forward slash in the example tells the computer to look in the current folder, or directory, for the  __styles.css__ file.

The __link__ element should be placed inside the head element as seen in the following example:

        <head>
            <meta charset="UTF-8"/>
            <meta name="viewport"content="width=device-width,initial-scale=1.0"/>
            <title>Examples of the link element</title>
            <link rel="stylesheet"href="./styles.css"/>
        </head>

Often times you will see multiple __link__ elements inside a professional codebase that link to different stylesheets, fonts, and icons. Here is an example of using the link element to link to an external Google Font called _Playwright Cuba_:

        <link rel="preconnect"href="https://fonts.googleapis.com"/>
        <link rel="preconnect"href="https://fonts.gstatic.com"crossorigin/>
        <link 
            rel="stylesheet"
            href="https://fonts.googleapis.com/css2?family=Playwrite+CU:wght@100..400&display=swap"            
        />

Google fonts are a set of free and open source custom fonts that you can use inside any project. You can choose which fonts you would like to use and Google will provide you with the necessary HTML and CSS code. In this example, the __preconnect__ value for the __rel__ attribute tells the browser to create an early connection to the value specified in the __href__ attribute. This is done to speed up loading times for these external resources.

Another common use case for the link element is to link to icons. Here is an example of linking to a favicon:

        <link rel="icon"href="favicon.ico"/>

A favicon, which is short for favorite icon, is a small icon typically displayed in the browser tab next to the site title.

#####   WHAT IS AN HTML BOILERPLATE, AND WHY IS IT IMPORTANT?

#####

### Introduction to CSS
-   CSS is used to style a webpage

### Introduction to JavaScript
-   JavaScript adds interactivity to a webpage