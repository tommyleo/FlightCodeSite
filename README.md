# FlightCodeSite

Static landing page for FlightCode and FlightCodePI. The `public` directory contains the HTML, CSS, and assets to publish. No build step is required.

## Preview

Open `public/index.html` to preview the landing page. The configurator link points to `/configurator/`, which is available once the IIS virtual directory is configured.

## Deploy to IIS

1. Copy the contents of `public` to a dedicated directory on the server, such as `C:\inetpub\FlightCodeSite`.
2. In the FlightCode IIS site, add a virtual directory named `configurator` and point it to the existing configurator deployment directory.
3. Over HTTPS, verify that `/configurator/` loads the page, assets, and firmware files. Test the USB connection from the browser as well.
4. Set the physical path of the IIS site root to the new landing page directory and make sure `index.html` is a default document.
5. Check the home page and the configurator link on the public domain.

To add a page, create a directory under `public` with its own `index.html` and link to it from the navigation.
