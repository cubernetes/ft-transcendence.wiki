# Context

- https://github.com/cubernetes/ft-transcendence/blob/26687b7f256e27bce143ba1f7b412e925c3d05fa/Makefile#L33

# Explanation of the SITES variable:

- $(DEV_SITES) is a space-separated list of sites (i.e. "http://localhost https://whatever http://127.0.0.1")
- then we're printing that string and pipe it through sed to do some transormation of that strings
- namely, what we want is do turn every http site into a https site (for tls), BUT ALSO keep the old http site
- Therefore, the example string from above would turn into this:
- "http://localhost https://localhost https://whatever http://127.0.0.1 https://127.0.0.1"
- note that both http sites got turned into https sites, but the one https site that was already there was not downgraded to http, this is intentional
- The sed command matches for sites by searching for this pattern: 'http\(:\/\/[^[:space:]]*\) '
- That pattern captures the part after the http. In the replacement, it then uses the capture twice to generate the http and also the https site.

# Explanation of the CADDY_EXTRA_GLOBAL_DIRECTIVES variable:

- This one is merely to add extra directives to caddy. The reason to put it inside a printf call is to allow
  for multiple lines (== multiple directives). The 'auto_https disable_redirects' directive is to disable
  automatic redirect from http to https

# Explanation of the CADDY_EXTRA_SITE_DIRECTIVES variable:

- Similar to the other CADDY... variable, this one is to add directives to the main site block in the Caddyfile
  which is needed because especially for local development we want to use self-signed certificates and therefore
  need to specify the 'tls internal' option
