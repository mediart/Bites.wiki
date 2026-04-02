<p>Shortcodes in this CMS work exactly like <a href="https://wordpress.org/documentation/article/shortcode/">WordPress Shortcodes</a>. You wrap the tag in square brackets, and the engine replaces it with dynamic content or complex HTML during page rendering.</p>

<hr>

<h3>List of Available Shortcodes</h3>

<table>
  <thead>
    <tr>
      <th>Shortcode</th>
      <th>Primary Attribute</th>
      <th>Possible Values / Keys</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><code>[siteinfo]</code></td>
      <td><code>var</code></td>
      <td>site_title, tagline, contact, domain, facebook, youtube, x, whatsapp</td>
    </tr>
    <tr>
      <td><code>[post]</code></td>
      <td><code>field</code></td>
      <td>post_title, post_date, post_author, ID, post_name</td>
    </tr>
    <tr>
      <td><code>[meta]</code></td>
      <td><code>key</code></td>
      <td>Any custom field key (e.g., reading_time, subtitle)</td>
    </tr>
    <tr>
      <td><code>[section]</code></td>
      <td><code>id</code></td>
      <td>Any Meta ID or Block ID (Supports Nesting)</td>
    </tr>
    <tr>
      <td><code>[goldRates]</code></td>
      <td><em>(None)</em></td>
      <td>Displays 24K PKR Rates (Tola, Gram, Ounce)</td>
    </tr>
  </tbody>
</table>

<hr>

<h3>Shortcode Details</h3>

<h4><code>[siteinfo]</code></h4>
<p>Connects to global environment settings. Use this to keep branding and social links consistent. If a value like the WhatsApp number changes in the config, it updates everywhere automatically.</p>

<h4><code>[post]</code></h4>
<p>Accesses the main post object properties. This is used to dynamically display database fields belonging to the current page or post.</p>

<h4><code>[meta]</code></h4>
<p>Pulls data from the <code>post_meta</code> table. Specifically used for custom data points or technical SEO fields attached to a specific post.</p>

<h4><code>[section]</code></h4>
<p>A recursive tool that fetches content from a Meta ID. If the injected section contains other shortcodes, the engine will parse those as well before final rendering.</p>

<h4><code>[goldRates]</code></h4>
<p>An automation shortcode. It triggers a request to the <code>ExchangeRate</code> layer to fetch the latest market prices and renders a pre-styled Bootstrap card.</p>
