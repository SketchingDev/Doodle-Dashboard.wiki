The dashboard works using the following elements:

 * **Data Source** - The external sources of information you want to display on the dashboard
 * **Filters** - Filters items from data sources based on customisable criteria
 * **Handler** - Draws information from the filtered items to the display
 * **Display** - The display attached to the device

The workings of the dashboard can be summarised by looking at how to display the latest weather:

1. Data Source - Configure the dashboard to poll the BBC's weather RSS feed
2. Filtering - Keep items from previous step that contain the text 'weather'
3. Handler - Using items from previous step draw the relevant image to the dashboard based on the presence of the
keyword of 'rain', 'sun', 'cloud' or 'storm'