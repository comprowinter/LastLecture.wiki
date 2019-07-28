Whenever we get more Last Lectures, they need to be properly implemented. To be implemented, the speech needs its own HTML page and be added to the list of speeches.

## Making the HTML page
Last Lecture pages are kept in docs -> html -> pages.
1. The page is named YYYY_FIRLAS.HTML. Start by copying ##TEMPLATE##.html into your new page.
2. In your new HTML page, begin by changing the title tag in head. It should look like this:
><title>Last Lectures | [The full title of the lecture]</title>
3. Next, add the title and author of the lecture. The h1 tag is for the title and the h5 tag is for the author.
>\<h1>The full title of the lecture\</h1>
><br>\<h5>First Last\</h5>
4. Add the Lecture. Maintain the original format as much as is possible. Using \<p> tags for paragraphs is good, and fixing some punctuation or capitalization might make sense, but change the actual lecture as little as possible.

## Adding the lecture to all.html
The HTML page you've made needs to be added to docs -> html -> all.html. Currently the lectures are only sorted by the year, so keep your new lecture with lectures of its year.
1. Add a new row to the table in all.html.
2. The first element of the row is the year, the second is author, and the third is the title of the lecture.
3. Make the title of the lecture a hyperlink to the lecture you made in docs -> html -> pages.

Here is an example of how the table row might look like:
>\<tr>
><br>\<td>YYYY\</td>
><br>\<td>First Last\</td>
><br>\<td>\<a href="./pages/YYYY_FirLas.html">The full name of the lecture\</a>\</td>
><br>\</tr>