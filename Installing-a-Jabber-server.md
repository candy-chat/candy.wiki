# Installing a Jabber server

## Openfire
Follow the instructions in the official [[Openfire installation guide|http://www.igniterealtime.org/builds/openfire/docs/latest/documentation/install-guide.html]].

### Configuration
1. Go to http://yourserver:9090/ and login with username/password for your admin account.
2. Enable HTTP-Bind
  1. Go to *Server => Server Settings => HTTP Binding.*
  2. Set settings like on the screenshot:
![Openfire HTTP Bind enabling](http://amiadogroup.github.com/candy/public/wiki/screenshots/openfire-enable-http-bind.png)
3. Create a MUC room: (in Admin panel) *Group Chat => Room Administration => Create new room*
4. Enable plugin *Client Control* to support autojoin (*Plugins => Available Plugins*)
  * Go to *Server => Client Management => Group Chat Bookmarks* and add a new bookmark for all Users with Auto-Join enabled.

#### Tips & Tricks

* If you want to attach a database for the users, take a look at [[Database installation Guide|http://www.igniterealtime.org/builds/openfire/docs/latest/documentation/database.html]]
  * **Attention:** The settings need to be done in *Server => Server Properties* and not, as described in the guide, in openfire.xml.
* If you're suffering from Memory leaks, set in the Server Property _xmpp.pep.enabled_ to _false_ (*Server => Server Properties*, at the bottom of the page you can add a new property.)
* If you have problems with some users get disconnected often: Try using [[Punjab as the HTTP-Binding service|https://github.com/twonds/punjab]] and disable the integrated HTTP-Bind from Openfire
  * We use that and it works very well.
* If you installed Client Control plugin and want to restrict the clients which are allowed to connect to *Candy*, got to *Server => Client Management => Permit Clients* and set the following setting:
![Openfire Restrict clients](http://amiadogroup.github.com/candy/public/wiki/screenshots/openfire-restrict-clients.png)
  * Note the "Candy" below "Add Other Client"

## Ejabberd
Follow the instructions in the official [[Ejabberd installation guide|http://www.process-one.net/docs/ejabberd/guide_en.html#htoc4]].

### Configuration
1. Enable mod_http_bind - [[Instructions|http://www.process-one.net/docs/ejabberd/guide_en.html#htoc44]]
  * Example configuration of HTTP-Bind: `{5280, ejabberd_http, [ http_poll, http_bind, web_admin ]}`
  * Alternatively, you can add to ejabberd.cfg the following line (marked with %):
<pre><code>{modules,
    [
        {mod_http_bind, []}, % <-- only this line is added
</code></pre>
2. Fully activate the multi user chat (MUC):
<pre><code>  {mod_muc,      [
                  {host, "conference.@HOST@"}, % <-- uncomment this line and make sure conference.myhost.com 
                                               %     is available in your /etc/hosts and DNS entries
</code></pre>
2. Create a room (`room@conference.yourhost.com`) using a desktop client like Pidgin or with ejabberdctl. Don't forget to pass `autojoin: ['room@conference.yourhost.com']` to `Candy.init()`.

## Prosody
First [[download Prosody|http://prosody.im/download]] and follow the [[installation instructions|http://prosody.im/doc/install]] for your platform.

### Configuration
To configure BOSH support take a look at Prosody's documentation for [[setting up BOSH|http://prosody.im/doc/setting_up_bosh]] which covers configuring Prosody and setting up a proxy (e.g. Apache, lighttpd or nginx) or CORS for cross-domain support.

## Other Jabber servers
There are [plenty of other Jabber servers](http://xmpp.org/xmpp-software/servers/) out there. Refer to their manual for more information.