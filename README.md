# lunalux-2110.com

One static page. No build step.

## Put it on Cloudflare

1. Cloudflare dashboard → Workers & Pages → Create → Pages → Connect to Git → `lunalux-2110/site`.
2. Framework preset *None*, build command empty, output directory `/`. Deploy.
3. In the project: Custom domains → add `lunalux-2110.com`, then add `www.lunalux-2110.com`.
4. At the registrar, set the nameservers to the two Cloudflare shows you.
5. Wait for the domain to show *Active*.
