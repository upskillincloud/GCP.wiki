<html>
<body>
<!--StartFragment--><html><head></head><body><div class="prose dark:prose-invert inline leading-relaxed break-words min-w-0 [word-break:break-word] prose-strong:font-medium [&amp;_&gt;*:first-child]:mt-0"><p class="my-2 [&amp;+p]:mt-4 [&amp;_strong:has(+br)]:inline-block [&amp;_strong:has(+br)]:pb-2">Both “Private Google Access” and “Private services access” are important GCP networking features for enabling private communication between your VPC workloads and Google services, but they serve distinct purposes and operate at different levels.</p>
<hr class="bg-subtle h-px border-0" node="[object Object]">
<h2 class="mb-2 mt-4 font-display font-semimedium text-base first:mt-0 md:text-lg [hr+&amp;]:mt-4" id="private-google-access">Private Google Access</h2>
<ul class="marker:text-quiet list-disc">
<li class="py-0 my-0 prose-p:pt-0 prose-p:mb-2 prose-p:my-0 [&amp;&gt;p]:pt-0 [&amp;&gt;p]:mb-2 [&amp;&gt;p]:my-0">
<p class="my-2 [&amp;+p]:mt-4 [&amp;_strong:has(+br)]:inline-block [&amp;_strong:has(+br)]:pb-2"><strong>Purpose:</strong><br>
Allows VM instances without external IP addresses to reach Google APIs and services over Google’s internal network, instead of using a public internet route.<span class="citation-nbsp"></span><span class="citation inline" rel="nofollow noopener" data-state="closed"><a rel="noopener" class="inline" target="_blank" href="https://docs.cloud.google.com/vpc/docs/private-google-access"><span class="relative -mt-px select-none whitespace-nowrap -top-px font-sans text-base text-foreground selection:bg-super/50 selection:text-foreground dark:selection:bg-super/10 dark:selection:text-super"><span class="text-3xs rounded-badge group min-w-4 cursor-pointer text-center align-middle font-mono tabular-nums py-[0.1875rem] leading-snug px-[0.3rem] [@media(hover:hover)]:hover:bg-super dark:[@media(hover:hover)]:hover:text-inverse [@media(hover:hover)]:hover:text-white border-subtlest ring-subtlest divide-subtlest bg-subtle"><span class="relative -mt-px inline-block align-middle max-w-[25ch] overflow-hidden">cloud.google</span><span class="ml-xs -mt-px mr-px inline-block align-middle"><span class="opacity-50">+1</span></span></span></span></a></span>​</p>
</li>
<li class="py-0 my-0 prose-p:pt-0 prose-p:mb-2 prose-p:my-0 [&amp;&gt;p]:pt-0 [&amp;&gt;p]:mb-2 [&amp;&gt;p]:my-0">
<p class="my-2 [&amp;+p]:mt-4 [&amp;_strong:has(+br)]:inline-block [&amp;_strong:has(+br)]:pb-2"><strong>Configuration Level:</strong><br>
Enabled on a subnet level, so applies to all VM instances in that subnet.</p>
</li>
<li class="py-0 my-0 prose-p:pt-0 prose-p:mb-2 prose-p:my-0 [&amp;&gt;p]:pt-0 [&amp;&gt;p]:mb-2 [&amp;&gt;p]:my-0">
<p class="my-2 [&amp;+p]:mt-4 [&amp;_strong:has(+br)]:inline-block [&amp;_strong:has(+br)]:pb-2"><strong>Use Case:</strong><br>
Securely access Google services like Cloud Storage, BigQuery, or Google API endpoints from private IP-only VMs.<br>
Example: VM with only an internal IP and Private Google Access enabled can reach <code>storage.googleapis.com</code> for backups or analytics without any public NAT or external IP.<span class="citation-nbsp"></span><span class="citation inline" rel="nofollow noopener" data-state="closed"><span class="relative -mt-px select-none whitespace-nowrap -top-px cursor-pointer font-sans text-base text-foreground selection:bg-super/50 selection:text-foreground dark:selection:bg-super/10 dark:selection:text-super"><span class="text-3xs rounded-badge group min-w-4 cursor-pointer text-center align-middle font-mono tabular-nums py-[0.1875rem] leading-snug px-[0.3rem] [@media(hover:hover)]:hover:bg-super dark:[@media(hover:hover)]:hover:text-inverse [@media(hover:hover)]:hover:text-white border-subtlest ring-subtlest divide-subtlest bg-subtle"><svg role="img" class="inline-flex fill-current tabler-icon -mt-px inline-block align-middle opacity-80 mr-xs" width="12" height="12"><use xlink:href="#pplx-icon-brand-youtube"></use></svg><span class="relative -mt-px inline-block align-middle">youtube</span><span class="ml-xs -mt-px mr-px inline-block align-middle"><span class="opacity-50">+1</span></span></span></span></span>​</p>
</li>
<li class="py-0 my-0 prose-p:pt-0 prose-p:mb-2 prose-p:my-0 [&amp;&gt;p]:pt-0 [&amp;&gt;p]:mb-2 [&amp;&gt;p]:my-0">
<p class="my-2 [&amp;+p]:mt-4 [&amp;_strong:has(+br)]:inline-block [&amp;_strong:has(+br)]:pb-2"><strong>Security:</strong><br>
Reduces attack surface—no public IP, but still full access to Google APIs/services from inside VPC.</p>
</li>
</ul>
<hr class="bg-subtle h-px border-0" node="[object Object]">
<h2 class="mb-2 mt-4 font-display font-semimedium text-base first:mt-0 md:text-lg [hr+&amp;]:mt-4" id="private-services-access">Private Services Access</h2>
<ul class="marker:text-quiet list-disc">
<li class="py-0 my-0 prose-p:pt-0 prose-p:mb-2 prose-p:my-0 [&amp;&gt;p]:pt-0 [&amp;&gt;p]:mb-2 [&amp;&gt;p]:my-0">
<p class="my-2 [&amp;+p]:mt-4 [&amp;_strong:has(+br)]:inline-block [&amp;_strong:has(+br)]:pb-2"><strong>Purpose:</strong><br>
Establishes a private network connection (via VPC peering) that allows your VPC resources to access Google-managed services (e.g., Cloud SQL, Memorystore) using internal IPs, keeping all traffic off the public internet.<span class="citation-nbsp"></span><span class="citation inline" rel="nofollow noopener" data-state="closed"><a rel="noopener" class="inline" target="_blank" href="https://docs.cloud.google.com/vpc/docs/private-services-access"><span class="relative -mt-px select-none whitespace-nowrap -top-px font-sans text-base text-foreground selection:bg-super/50 selection:text-foreground dark:selection:bg-super/10 dark:selection:text-super"><span class="text-3xs rounded-badge group min-w-4 cursor-pointer text-center align-middle font-mono tabular-nums py-[0.1875rem] leading-snug px-[0.3rem] [@media(hover:hover)]:hover:bg-super dark:[@media(hover:hover)]:hover:text-inverse [@media(hover:hover)]:hover:text-white border-subtlest ring-subtlest divide-subtlest bg-subtle"><span class="relative -mt-px inline-block align-middle max-w-[25ch] overflow-hidden">cloud.google</span><span class="ml-xs -mt-px mr-px inline-block align-middle"><span class="opacity-50">+1</span></span></span></span></a></span>​</p>
</li>
<li class="py-0 my-0 prose-p:pt-0 prose-p:mb-2 prose-p:my-0 [&amp;&gt;p]:pt-0 [&amp;&gt;p]:mb-2 [&amp;&gt;p]:my-0">
<p class="my-2 [&amp;+p]:mt-4 [&amp;_strong:has(+br)]:inline-block [&amp;_strong:has(+br)]:pb-2"><strong>Configuration Level:</strong><br>
Configured at the VPC level, letting all subnets and resources in the VPC access selected Google services privately.</p>
</li>
<li class="py-0 my-0 prose-p:pt-0 prose-p:mb-2 prose-p:my-0 [&amp;&gt;p]:pt-0 [&amp;&gt;p]:mb-2 [&amp;&gt;p]:my-0">
<p class="my-2 [&amp;+p]:mt-4 [&amp;_strong:has(+br)]:inline-block [&amp;_strong:has(+br)]:pb-2"><strong>Use Case:</strong><br>
When you need your managed database instance, machine learning platform, or other Google service to have a private IP in your VPC so applications can connect directly and securely.<br>
Example: You spin up a Cloud SQL database with a private IP, and your VMs connect to it using VPC routing, no public access required.<span class="citation-nbsp"></span><span class="citation inline" rel="nofollow noopener" data-state="closed"><a rel="noopener" class="inline" target="_blank" href="https://googlecloudarchitect.us/private-service-access-vs-google-private-access/"><span class="relative -mt-px select-none whitespace-nowrap -top-px font-sans text-base text-foreground selection:bg-super/50 selection:text-foreground dark:selection:bg-super/10 dark:selection:text-super"><span class="text-3xs rounded-badge group min-w-4 cursor-pointer text-center align-middle font-mono tabular-nums py-[0.1875rem] leading-snug px-[0.3rem] [@media(hover:hover)]:hover:bg-super dark:[@media(hover:hover)]:hover:text-inverse [@media(hover:hover)]:hover:text-white border-subtlest ring-subtlest divide-subtlest bg-subtle"><span class="relative -mt-px inline-block align-middle max-w-[25ch] overflow-hidden">googlecloudarchitect</span><span class="ml-xs -mt-px mr-px inline-block align-middle"><span class="opacity-50">+1</span></span></span></span></a></span>​</p>
</li>
<li class="py-0 my-0 prose-p:pt-0 prose-p:mb-2 prose-p:my-0 [&amp;&gt;p]:pt-0 [&amp;&gt;p]:mb-2 [&amp;&gt;p]:my-0">
<p class="my-2 [&amp;+p]:mt-4 [&amp;_strong:has(+br)]:inline-block [&amp;_strong:has(+br)]:pb-2"><strong>Security:</strong><br>
Isolates managed services traffic, keeps data flow internal, meets regulatory or compliance requirements for private connectivity.</p>
</li>
</ul>
<hr class="bg-subtle h-px border-0" node="[object Object]">
</body>
</html>

<html>
<body>
<!--StartFragment--><html><head></head><body>
Feature | Purpose | Where Set | Main Use Case | Security
-- | -- | -- | -- | --
Private Google Access | VMs access Google APIs sans public IP | Subnet | API calls to Google services from private VMs | Avoids public IP exposure for API/service calls
Private Services Access | VPC to Google-managed svc (e.g. SQL) | VPC | Create private IPs for Google managed services | Internal-only connectivity for managed services

</body></html><!--EndFragment-->
</body>
</html>