## Code format

All twa codes come in the format `TWA-XXYY`, where `XX` is the stage number and `YY` uniquely identifies the code. The order of unique code identifiers (the `YY`s) is **not** guaranteed.

For example, the hypothetical `TWA-3522` would indicate a negative result in stage `35`, identified as `22`.

These are all of the codes twa currently uses.

If a link is red, it doesn't have a page yet! You can help contribute one by following the format in [[TWA-0001]].

* [[TWA-0001]]: "Expected port 443 to be open, but it isn't"
* [[TWA-0101]]: "HTTP redirects to HTTPS using a 302"
* [[TWA-0102]]: "HTTP redirects to HTTP (not secure)"
* [[TWA-0103]]: "HTTP doesn't redirect at all"
* [[TWA-0201]]: "Skipping security checks due to no secure channel"
* [[TWA-0202]]: "Strict-Transport-Security max-age is less than 6 months"
* [[TWA-0203]]: "Strict-Transport-Security, but no includeSubDomains"
* [[TWA-0204]]: "Strict-Transport-Security, but no preload"
* [[TWA-0205]]: "Strict-Transport-Security missing"
* [[TWA-0206]]: "X-Frame-Options is 'sameorigin', consider 'deny'"
* [[TWA-0207]]: "X-Frame-Options is 'allow-from', consider 'deny' or 'none'"
* [[TWA-0208]]: "X-Frame-Options missing"
* [[TWA-0209]]: "X-Content-Type-Options missing"
* [[TWA-0210]]: "X-XSS-Protection is '0'; XSS filtering disabled"
* [[TWA-0211]]: "X-XSS-Protection sanitizes but doesn't block, consider mode=block?"
* [[TWA-0212]]: "X-XSS-Protection missing"
* [[TWA-0213]]: "Referrer-Policy specifies '\${rp}', consider 'no-referrer'?"
* [[TWA-0214]]: "Referrer-Policy missing"
* [[TWA-0215]]: "Content-Security-Policy 'default-src' is '\${csp_default_src}'"
* [[TWA-0216]]: "Content-Security-Policy 'default-src' is missing"
* [[TWA-0217]]: "Content-Security-Policy has one or more 'unsafe-inline' policies"
* [[TWA-0218]]: "Content-Security-Policy has one or more 'unsafe-eval' policies"
* [[TWA-0219]]: "Content-Security-Policy missing"
* [[TWA-0220]]: "Feature-Policy missing"
* [[TWA-0301]]: "Site sends 'Server' with what looks like a version tag: \${server}"
* [[TWA-0302]]: "Site sends a long 'Server', probably disclosing version info: \${server}"
* [[TWA-0303]]: "Site sends '\${badheader}, probably disclosing version info: \${content}'"
* [[TWA-0401]]: "SCM repository being served at: \${url}"
* [[TWA-0402]]: "Possible SCM repository being served (maybe protected?) at: \${url}"
* [[TWA-0403]]: "Environment file being served at: \${url}"
* [[TWA-0404]]: "Possible environment file being served (maybe protected?) at: \${url}"
* [[TWA-0501]]: "No robots file found at: \${domain}/robots.txt"
* [[TWA-0502]]: "robots.txt lists what looks like an admin panel"
* [[TWA-0503]]: "robots.txt lists what looks like CGI scripts"
* [[TWA-0601]]: "No CAA records found"
* [[TWA-0602]]: "Domain doesn't specify any valid issuers"
* [[TWA-0603]]: "Domain explicitly disallows all issuers"
* [[TWA-0604]]: "Domain doesn't specify any violation reporting endpoints"
* [[TWA-0701]]: "Domain is listening on a development/backend port: \${dev_port}"
* [[TWA-0801]]: "cookie '\${cookie_name}' has 'secure' but no 'httponly' flag"
* [[TWA-0802]]: "cookie '\${cookie_name}' has no 'secure' flag"