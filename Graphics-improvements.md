<img width="130" height="130" alt="rotator" src="https://github.com/user-attachments/assets/95805bc4-06f2-49e1-b0e1-54146def2417" />
<img width="130" height="130" alt="Gemini_Generated_Image_3yyqwo3yyqwo3yyq" src="https://github.com/user-attachments/assets/de2cfb0c-7cc1-4411-9d5c-05e541e66287" />


<img width="130" height="130" alt="teleporter" src="https://github.com/user-attachments/assets/42d19681-6e71-4020-aef4-d95405aab414" />
<img width="130" height="130" alt="Gemini_Generated_Image_xn5fqzxn5fqzxn5f" src="https://github.com/user-attachments/assets/69c6d7f2-8406-4248-acd0-9f5d5bdcfbec" />



 how do i keep a 13x13 pixel png from not becoming blurry when scaled up

This is a common issue when scaling up very small, pixel-art images. To keep a 13x13 pixel PNG from becoming blurry when scaled up, you need to use a "Nearest Neighbor" resampling method.

Here's why this method works and how to apply it:

🖼️ Why Images Get Blurry

When you scale a small image (like 13×13) to a larger size (e.g., 130×130), the image editing software has to create new pixels.

    Bilinear/Bicubic Resampling (Bad for Pixel Art): This is the default method for photos. It tries to make the image look smooth by averaging the colors of the surrounding pixels, which results in a blurry, interpolated look.

    Nearest Neighbor (Good for Pixel Art): This method simply copies the color of the nearest original pixel to fill the new, larger pixel. This keeps the sharp, blocky edges of the original pixel art intact.

🛠️ How to Apply Nearest Neighbor Scaling

The steps vary slightly depending on the software you use:

1. Dedicated Pixel Art Editors (Recommended)

Programs like Aseprite or Paint.NET are optimized for this and usually handle it automatically, or have a clear "scale pixel-perfect" option.

2. Standard Photo Editors (e.g., GIMP, Photoshop)

You must explicitly set the interpolation method when resizing.

    In Photoshop:

        Go to Image > Image Size... (or Ctrl/Cmd + Alt + I).

        Enter the new dimensions (e.g., 130×130).

        Under the Resample dropdown menu, select "Nearest Neighbor (preserve hard edges)".

        Click OK.

    In GIMP:

        Go to Image > Scale Image...

        Enter the new dimensions.

        Under Quality, change the Interpolation method to "None" (which is GIMP's term for Nearest Neighbor).

        Click Scale.

3. Web Development / HTML

If you are displaying the image on a website, you can use CSS to force the browser to use a pixelated scaling method, even if you just use a normal <img src="..."> tag.
CSS

/* Apply this style to the <img> element */
.pixel-art {
    image-rendering: crisp-edges;
    image-rendering: pixelated; /* Modern browser support */
}

By using Nearest Neighbor or its software equivalent, your small 13×13 pixels will be scaled up by an equal factor (e.g., 10×10 times) resulting in large, sharp, blocky pixels instead of a blurry mess.

Would you like me to find the specific steps for a different image editing program?

