# Welcome to the wiki of comax-finder-web

## Purpose & Functionality

comax-finder-web is a web application that simplifies the process of selecting the right COMAX rebar box for your specific use case. By taking in five parameters, the app filters out and picks the most suitable COMAX box for your situation. It also provides you with a downloadable .dwg file containing the chosen COMAX box with the correct dimensions.

## Installation & Setup

The app is designed to work as is and does not require any complex installation process. To set it up, you simply need a place to host the files. You can use platforms like Cloudflare Pages or GitHub Pages for hosting.

The COMAX details are stored in a JSON file available in the source code or you can access it using the following CDN URL: `https://cdn.rllnd.com/comax_data.json` if you wish to do so. It's hosted on a cloudflare R2 storage so don't worry I wont shut it down.

## Usage

To use comax-finder-web, follow these steps:

1. Input the required parameters in the form:
   - Wall height [cm]
   - Rebar overall diameter [mm]
   - Rebar overall spacing [mm]
   - First wall to get cast thickness [mm]
   - Second wall to get cast thickness [mm]

2. The app will then choose the most suitable COMAX box based on your input.

3. A pop-up will appear, displaying the app's chosen COMAX box.

4. You can download the corresponding .dwg file for the selected COMAX box and/or see why the app chose this box.

## COMAX Rebar Boxes

For detailed documentation on COMAX rebar boxes, please refer to the Ancotech documentation.

## Algorithm and Choice Logic

The app uses a series of filters to determine the most appropriate COMAX box for your use case:

1. **Rebar Diameter Filter**: If you input a specific rebar diameter (e.g., Ø12mm), the app automatically rules out any boxes with a diameter smaller than the specified value.

2. **Rebar Spacing Filter**: If you input a specific rebar spacing (e.g., 150mm), the app filters out any boxes that do not match the specified spacing. This is important for proper force distribution.

3. **Wall Thickness Filters**: The app considers the thickness of the first and second walls to be cast. It finds boxes with a range that accommodates your input thickness.

4. **Width of COMAX (p) Filter**: This filter ensures that the selected COMAX box fits within the first wall thickness, preventing it from extending outside the wall.

5. **Return Rebar Length (b) Filter**: This filter ensures that the rebar loop in the first wall does not protrude from the wall and respects the minimum rebar spacing between the cast panel and the rebar.

## Code Documentation

*To be added*

## Examples

*To be added*

## FAQ

### How can I be sure it chose the right box?

Simply click the button on the right of the download button that says "Why this choice?" and you will receive an explanation for the app's selection.

### Do you record any data?

No, the app does not record any user data.

## Troubleshooting

*To be added*

## Licensing

comax-finder-web is free to use for personal and enterprise purposes. However, it is not permitted to use the app in a commercial way.

## Contact

If you encounter any issues or have questions, you can reach out to the project maintainer:

- Email: guillaume@rllnd.com
- Website: contact.rllnd.com