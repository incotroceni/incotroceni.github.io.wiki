# Adding an image in a page

- add the image in the `assets/images` folder
- insert the following code in the page
```
{% include figure.html image="../assets/images/IMAGE_NAME_HERE" position="center" %}
```

# Adding a button in a page

- insert the following code in the page
```
{% include button.html text="TEXT TO DISPLAY ON THE BUTTON" link="BUTTON LINK" %}
```

# Adding a centered & responsive google form

- insert the following code in the page
```
<div class="container" style="position: relative;  overflow: hidden;  width: 100%;  padding-top: 56.25%; height: 1000px">

       <iframe src="https://docs.google.com/forms/d/e/1FAIpQLSfYH382upLpyKbiTtv_nGYfQZSsNNhszk9ulLNOq3dHpuQ9UA/viewform?embedded=true" frameborder="0" marginheight="0" marginwidth="0" style="position: absolute;top: 0;left: 0;bottom: 0;right: 0;width: 100%;height: 100%;">Loading…</iframe>

</div>
```

# Add a custom autoreply to your google form

[Follow these steps](https://github.com/incotroceni/incotroceni.github.io/wiki/Add-a-custom-autoreply-to-your-google-form)