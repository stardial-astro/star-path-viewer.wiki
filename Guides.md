# Guides

The application computes a celestial body’s positions on a given date on the celestial sphere. It generates a diagram with a curved path representing the apparent motion in the observer’s local horizontal coordinate system.

The input form is divided into three sections: `LOCATION`, `LOCAL DATE`, and `CELESTIAL OBJECT`. The button `DRAW STAR PATH` (`DRAW` for short) is used to submit the request. The results will be placed on the same page below this button.

Some of the features can also be regarded as handy gizmos, e.g., if you would like to know the coordinates of a specific location, the equinoxes/solstices of any year, do calendar conversion, look up a star’s Hipparcos Catalogue number by its name, or, specify any star or planet that shows up tonight to see the times of sunrise/sunset and twilight stages.

## Input

After filling out all required fields, click `DRAW STAR PATH` (hereafter called `DRAW`) to generate a diagram and a table of its rising/setting/meridian-transit/twilight times.

### Location

The observer’s geographic coordinates are required. There are three ways to specify the location.

- Find My Location

In the `SEARCH ADDRESS` tab, click the GPS icon in the search bar to find the address of the current location. This step will also assign the coordinates of this location.

If the GPS fails, the IP location will be returned.

<img alt="thumbnail" src="https://stardial-astro.github.io/star-path-data/screenshots/iKr_Image_1.png" width="745">

- Search Address

While typing in the search bar, the query will be sent to the geocoding service. Suggestions will be retrieved and shown in the system language.

<img alt="thumbnail" src="https://stardial-astro.github.io/star-path-data/screenshots/40A_Image_2.png" width="720">

The default geocoding API is [Nominatim](?tab=t.u3psio845x3b#heading=h.cpt3dlgbt6in) using [OpenStreetMap](https://www.openstreetmap.org/) data. If this API is inaccessible, e.g., querying from mainland China, [Baidu’s service](?tab=t.u3psio845x3b#heading=h.vzfh9f3xi0dz) will be called instead.

<img alt="thumbnail" src="https://stardial-astro.github.io/star-path-data/screenshots/yjU_Image_3.png" width="720">

After setting up an address, the latitude and longitude will be stored, which is the data we need to construct the query. If you switch to the `ENTER COORDINATES` tab, you’ll see that the fields have already been filled out. Note that if you switch back to `SEARCH ADDRESS`, the address and coordinates will be cleared.

<img alt="thumbnail" src="https://stardial-astro.github.io/star-path-data/screenshots/3Aw_Image_4.png" width="720">

- Enter Latitude/Longitude

Apart from providing an address, you can directly fill out the latitude and longitude in the `ENTER COORDINATES` tab. These decimal values will be passed to the program to determine the observer’s local horizontal coordinate system.

### Local Date

Specify the observer’s local date by filling out all the fields or querying an equinox/solstice date as a quick entry.

- Enter a Date in the Gregorian or Julian Calendar

The valid date range is from February 23, 3001 BCE (Julian) to May 6, 3000 CE.

<img alt="thumbnail" src="https://stardial-astro.github.io/star-path-data/screenshots/OIU_Image_5.png" width="720">

The `Year` follows the [astronomical year numbering](https://en.wikipedia.org/wiki/Astronomical_year_numbering). `0` equals 1 BCE, and `-1` equals 2 BCE.

There is no date conversion when switching from one calendar to another. Dates in both calendars will be returned along with the star path diagram.

- Query the Equinox/Solstice Date

Give a year, then toggle on one of the four equinox/solstice buttons on the `Quick Entry` panel to determine the date in standard time. A location must be specified as well to validate this feature.

In the southern hemisphere, the vernal equinox is the March equinox, the summer solstice is the June solstice, etc.

<img alt="thumbnail" src="https://stardial-astro.github.io/star-path-data/screenshots/uOP_Image_6.png" width="720">

<img alt="thumbnail" src="https://stardial-astro.github.io/star-path-data/screenshots/P9K_Image_7.png" width="720">

The returned date shown in the `Month` and `Day` fields is always in the Gregorian calendar, even if the year is before 1582 when the Gregorian calendar was instituted. This configuration is for maintaining consistency, as the vernal equinox in the Gregorian calendar is typically around March 20 or 21. Dates in the Julian calendar will be displayed later in the results.

Click the equinox/solstice button again to toggle it off and enable manual input for the month and day.

### Celestial Object

Specify a target using any of the following methods.

- Select a Planet

<img alt="thumbnail" src="https://stardial-astro.github.io/star-path-data/screenshots/Vv7_Image_8.png" width="720">

- Provide a Star’s Hipparcos Catalogue Number (HIP)

Query a number, then select one suggestion from the drop-down list.

Only up to 10 items are shown on the list at a time.

Any available Bayer Designation, proper name, or Chinese name of the star will be displayed next to its HIP. However, only the number is what we expect and will be used to construct the request.

<img alt="thumbnail" src="https://stardial-astro.github.io/star-path-data/screenshots/kxk_Image_9.png" width="720">

The range of HIP is limited to from 1 to 118322. Although there are stars with higher HIP in the Hipparcos Catalogue, those are barely needed in our app’s user scenarios. If the HIP is invalid in our system, even if the number is within the range, a notification will appear after submitting the request by clicking the `DRAW` button. 

<img alt="thumbnail" src="https://stardial-astro.github.io/star-path-data/screenshots/EWg_Image_10.png" width="720">

<img alt="thumbnail" src="https://stardial-astro.github.io/star-path-data/screenshots/m8z_Image_11.png" width="720">

- Search HIP by Proper Name or Bayer Designation

Query a name (case-insensitive) and choose a star from the drop-down list to get its HIP.

Proper name:

<img alt="thumbnail" src="https://stardial-astro.github.io/star-path-data/screenshots/nQz_Image_12.png" width="720">

Bayer Designation:

<img alt="thumbnail" src="https://stardial-astro.github.io/star-path-data/screenshots/VSI_Image_13.png" width="720">

The Greek Romanization is as follows:

α - alf		β - bet		γ - gam		δ - del		ε - eps		ζ - zet

η - eta		θ - the		ι - iot		κ - kap		λ - lam		μ - mu

ν - nu		ξ - ksi		ο - omi		π - pi		ρ - rho		σ - sig

τ - tau		υ - ups		φ - phi		χ - chi/xi	ψ - psi		ω - ome

- Search HIP by Name in Traditional/Simplified Chinese or Pinyin

<img alt="thumbnail" src="https://stardial-astro.github.io/star-path-data/screenshots/3ri_Image_14.png" width="720">

When searching by pinyin, type no spaces between syllables. We use this same convention to display the pinyin in the results for a more compact appearance.

Type either `v`, `yu`, or `u` for `ü`.

- Specify Right Ascension (RA) and Declination (Dec) to Indicate a Target

Enter the International Celestial Reference System (ICRS) coordinates `RA` in **HMS** format and `Dec` in **DMS** format, or both in **decimal degrees**.

<img alt="thumbnail" src="https://stardial-astro.github.io/star-path-data/screenshots/mT4_Image_15.png" width="720">

<img alt="thumbnail" src="https://stardial-astro.github.io/star-path-data/screenshots/XNP_Image_16.png" width="720">

No proper motion is implemented if the target is given by RA/Dec since the values are coordinates of a point, which might not refer to an actual celestial body.

## Output

### Location/Date/Star Information

<img alt="thumbnail" src="https://stardial-astro.github.io/star-path-data/screenshots/h71_Image_17.png" width="720">

<img alt="thumbnail" src="https://stardial-astro.github.io/star-path-data/screenshots/4vt_Image_18.png" width="720">

If the requested star never rises on the given date observed from the given location, no diagram will be returned.

<img alt="thumbnail" src="https://stardial-astro.github.io/star-path-data/screenshots/IeX_Image_19.png" width="720">

### Star Path Diagram

<img alt="thumbnail" src="https://stardial-astro.github.io/star-path-data/screenshots/BFy_Image_20.png" width="520">

### Annotations

<img alt="thumbnail" src="https://stardial-astro.github.io/star-path-data/screenshots/JBj_Image_21.png" width="720">

Hover on the blue **ⓘ** to see descriptions.

<img alt="thumbnail" src="https://stardial-astro.github.io/star-path-data/screenshots/N3F_Image_22.png" width="720">

### Download the Image

The diagram can be downloaded as SVG, PNG, or PDF.

<img alt="thumbnail" src="https://stardial-astro.github.io/star-path-data/screenshots/zl0_Image_23.png" width="350">

Information is embedded in the SVG:

<img alt="thumbnail" src="https://stardial-astro.github.io/star-path-data/screenshots/XP4_Image_24.png" width="300">

and in the PDF:

<img alt="thumbnail" src="https://stardial-astro.github.io/star-path-data/screenshots/uZL_Image_25.png" width="320">

### Download the Table

The table of coordinates and times can be downloaded as CSV, JSON, or XLSX.

<img alt="thumbnail" src="https://stardial-astro.github.io/star-path-data/screenshots/6nx_Image_26.png" width="350">
