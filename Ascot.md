## Ascot Commands

<dl>
  <dt>!&lt;factoid&gt;</dt>
  <dd>play back a factoid <em>via <a href="https://github.com/hubot-scripts/hubot-factoids">hubot-factoid</a></em></dd>
  <dt>&lt;name&gt;++</dt>
  <dd>add a point to a thing <em>via <a href="https://github.com/hubot-scripts/hubot-plusplus">hubot-plusplus</a></em></dd>
  <dt>&lt;name&gt;--</dt>
  <dd>deduct a point from a thing <em>via <a href="https://github.com/hubot-scripts/hubot-plusplus">hubot-plusplus</a></em></dd>
  <dt>ascot adapter</dt>
  <dd>Reply with the adapter</dd>
  <dt>ascot alias &lt;factoid&gt; = &lt;factoid&gt;</dt>
  <dd>map a factoid to another factoid <em>via <a href="https://github.com/hubot-scripts/hubot-factoids">hubot-factoid</a></em></dd>
  <dt>ascot animate me &lt;query&gt;</dt>
  <dd>The same thing as `image me`, except adds a few parameters to try to return an animated GIF instead.</dd>
  <dt>ascot bottom &lt;amount&gt;</dt>
  <dd>show the bottom &lt;amount&gt; by score <em>via <a href="https://github.com/hubot-scripts/hubot-plusplus">hubot-plusplus</a></em></dd>
  <dt>ascot draw</dt>
  <dd>Fetches and displays a card.</dd>
  <dt>ascot drop &lt;factoid&gt;</dt>
  <dd>permanently forget a factoid <em>via <a href="https://github.com/hubot-scripts/hubot-factoids">hubot-factoid</a></em></dd>
  <dt>ascot echo &lt;text&gt;</dt>
  <dd>Reply back with &lt;text&gt;</dd>
  <dt>ascot erase &lt;user&gt; [&lt;reason&gt;]</dt>
  <dd>don't know what it does, but it sounds dangerous</dd>
  <dt>ascot factoids</dt>
  <dd>get a link to the raw factoid data <em>via <a href="https://github.com/hubot-scripts/hubot-factoids">hubot-factoid</a></em></dd>
  <dt>ascot forget &lt;factoid&gt;</dt>
  <dd>forget a factoid <em>via <a href="https://github.com/hubot-scripts/hubot-factoids">hubot-factoid</a></em></dd>
  <dt>ascot help</dt>
  <dd>Displays all of the help commands that ascot knows about.</dd>
  <dt>ascot help &lt;query&gt;</dt>
  <dd>Displays all help commands that match &lt;query&gt;.</dd>
  <dt>ascot image me &lt;query&gt;</dt>
  <dd>The Original. Queries Google Images for &lt;query&gt; and returns a random top result.</dd>
  <dt>ascot learn &lt;factoid&gt; = &lt;details&gt;</dt>
  <dd>learn a new factoid <em>via <a href="https://github.com/hubot-scripts/hubot-factoids">hubot-factoid</a></em></dd>
  <dt>ascot learn &lt;factoid&gt; =~ s/expression/replace/gi</dt>
  <dd>edit a factoid <em>via <a href="https://github.com/hubot-scripts/hubot-factoids">hubot-factoid</a></em></dd>
  <dt>ascot map me &lt;query&gt;</dt>
  <dd>Returns a map view of the area returned by `query`.</dd>
  <dt>ascot mustache me &lt;query&gt;</dt>
  <dd>Searches Google Images for the specified query and mustaches it.</dd>
  <dt>ascot mustache me &lt;url&gt;</dt>
  <dd>Adds a mustache to the specified URL.</dd>
  <dt>ascot ping</dt>
  <dd>Reply with pong</dd>
  <dt>ascot pug bomb N</dt>
  <dd>get N pugs</dd>
  <dt>ascot pug me</dt>
  <dd>Receive a pug</dd>
  <dt>ascot remember &lt;factoid&gt;</dt>
  <dd>remember a factoid <em>via <a href="https://github.com/hubot-scripts/hubot-factoids">hubot-factoid</a></em></dd>
  <dt>ascot score &lt;name&gt; [for &lt;reason&gt;]</dt>
  <dd>checks the score for &lt;name&gt; <em>via <a href="https://github.com/hubot-scripts/hubot-plusplus">hubot-plusplus</a></em></dd>
  <dt>ascot the rules</dt>
  <dd>Make sure ascot still knows the rules.</dd>
  <dt>ascot time</dt>
  <dd>Reply with current time</dd>
  <dt>ascot top &lt;amount&gt;</dt>
  <dd>shows the top &lt;amount&gt; <em>via <a href="https://github.com/hubot-scripts/hubot-plusplus">hubot-plusplus</a></em></dd>
  <dt>ascot translate me &lt;phrase&gt;</dt>
  <dd>Searches for a translation for the &lt;phrase&gt; and then prints that bad boy out.</dd>
  <dt>ascot translate me from &lt;source&gt; into &lt;target&gt; &lt;phrase&gt;</dt>
  <dd>Translates &lt;phrase&gt; from &lt;source&gt; into &lt;target&gt;. Both &lt;source&gt; and &lt;target&gt; are optional</dd>
  <dt>ascot youtube me &lt;query&gt;</dt>
  <dd>Searches YouTube for the query and returns the video embed link.</dd>
  <dt>ship it</dt>
  <dd>Display a motivation squirrel</dd>
</dl>

## Ascot Webhooks

### Ascot Scores

```
GET http://ascot-hubot.herokuapp.com/ascot/scores[?name=<name>][&direction=<top|botton>][&limit=<10>]
```

- View all scores: http://ascot-hubot.herokuapp.com/ascot/scores
- View scores for banana bread: http://ascot-hubot.herokuapp.com/ascot/scores?name=banana%20bread