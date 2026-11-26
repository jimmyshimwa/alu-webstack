# https_ssl

This project covers HTTPS and SSL: what they are, why traffic is encrypted, and what SSL termination means on a load balancer.

## Files

- `0-world_wide_web`: Bash script that uses `dig` and `awk` to display the record type and destination of the subdomains www, lb-01, web-01 and web-02 of a domain, or of one given subdomain.
- `1-haproxy_ssl_termination`: HAProxy configuration that terminates SSL for the www subdomain.
- `2-redirect_http_to_https`: HAProxy configuration that redirects HTTP to HTTPS with a 301.

## Usage


