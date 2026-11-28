# Web Development Series - Part 7 - 2 Astro Blogs, Contanerized with Docker

* Found Astro for no/minimal Javascript shipped to user's browsers! It is recommended for Static sites such as blogs and marketing sites
* I have second domain name but A record needs an IP address which I don't have. Right now, a sub-domain (*www*) had to be setup to point to Cloudflare Tunnel through a CNAME record
* Cloudflare notes that via *Flattening* feature, it should be possible to point the apex domain itself to this tunnel. I have to give this another try.
* Existing setup is:
  (www) Subdomain Name --> (Private IP + Port) Service URL --> (Docker Container) Nginx --> (Astro Build) dist/ directory
* I want to go to:
  Apex Domain Name --> (Private IP + Port) Service URL --> (Docker Compose, with extracted nginx.conf bearing 2 Server blocks) Nginx --> (Astro Builds) 2 distinct dist/ directories
* I would still keep my existing blog.fossterer.com served through Github Pages. I will redesign it to carry header, footer and many more features later (public comments etc.) using Astro and publish dist/ folder contents to Github
