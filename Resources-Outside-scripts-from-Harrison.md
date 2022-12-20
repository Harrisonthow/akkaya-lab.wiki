# Building the image carousel

So, say you want to add new carousel images or maybe even add new ones to different pages. The process is relatively straightforward. Add the carousels' tag in the "header" of your Markdown file, followed by images. I have included an example here from the main page:


    ---
    title: Home
    carousels:
      - images: 
        - image: /images/carousel/akkaya.jpg
        - image: /images/carousel/christmas.jpg
        - image: /images/carousel/wex.jpg
        - image: /images/carousel/lab.jpg
        - image: /images/carousel/dodd.jpg
    ---

Next, find the spot where you wish to integrate the carousel and add this segment of code:
`{% include carousel.html height="40" unit="%" duration="10" number="1" %}`

The height and unit elements are closely linked. Here, I have it set to 40% of the relative segment of the viewport. I'm not entirely sure how it works, in all honesty, but I found that 40% works just fine. 

The duration (in seconds) determines how much time passes before the next image is displayed.

The number refers to how many carousels you want on a page. I can't think of a reason you would like more than one for the entire site, let alone more than one on a page, but the option is there if you want it, I guess.