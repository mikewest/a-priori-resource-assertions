_A Priori_ Resource Assertions
==============================

Servers can configure a variety of characteristics regarding resources they deliver in response to
user agents' requests. These are often carried in HTTP headers or `<meta>` elements, which means
that those properties can't be known until a response is received. It also means that servers need
to carefully ensure that those configurations are properly delivered with all responses from an
origin, if the origin is to be sufficiently well-defended.

It would be ideal if there was a way to know about a server's critical assertions _a priori_, such
that user agents could make better decisions about how and whether to contact the server in the
first place, without waiting for a response.

Cookies have had some success at making names meaningful (`__Host-` and `__Secure-` prefixes are
widely used, `__Http-` and `__Host-Http-` were recently introduced). Likewise, hosts on the `.onion`
TLD [encode a key into their hostnames][onion]. Learning from both, it could be worth exploring
whether we could similarly encode meaning into otherwise opaque hostname values. We could likely
explore other options in other parts of a URL, perhaps [adjusting the scheme][privhttps] or imbuing
[the TLD][priv] or certain ports with more meaning.

I'll sketch a few use cases below for discussion.

[onion]: https://gitweb.torproject.org/torspec.git/tree/rend-spec-v3.txt
[privhttps]: https://github.com/privacycg/proposals/issues/36#issuecomment-1345723916
[priv]: https://github.com/privacycg/proposals/issues/36


Public-Key Assertions
---------------------

[Signature-based Integrity][sigsri] creates a mechanism by which servers can sign resources in a way
that user agents can easily verify. This allows websites to improve supply-chain integrity by
requiring signatures as proof of provenance, and servers can do the same to create more robust
guarantees beyond server authentication and transport security which the WebPKI can provide.

It would be lovely if we could strengthen this mechanism, for example by asserting that all
resources served from a particular origin must be signed, perhaps even with a particular key. Using
`.onion` as an example, we could shift signature-based assertions into a hostname by encoding a
public key in a well-known way. Prefixing a base32-encoded key with an algorithm identifier seems
like a reasonable place to start. In this model, all resources served from the following origin
would need to be signed with the private key associated with the Ed25519 public key encoded in the
leftmost subdomain:

```
https://ed25519-L6HQJ5VDVCJKVK553NWPE44JISJXOOLA2SRSLMIF73SG532DATYQ.example.site/
```

This would likely not be a terribly compelling addition from a user-facing perspective
(typing/visually verifying a base32-encoded key is not fun), but it could offer web developers some
interesting tools when they choose the origins from which they allow their pages to load resources.

From a specification perspective, this would be somewhat straightforward: Fetch could parse the
URL near the top of Main Fetch, and extend the request's [integrity metadata][integrity] as
appropriate to ensure signature enforcement (and that CSP and Integrity-Policy checks pass).

[sigsri]: https://wicg.github.io/signature-based-sri/
[integrity]: https://fetch.spec.whatwg.org/#concept-request-integrity-metadata


Public Subresources
-------------------

Servers can assert `Access-Control-Allow-Origin` and `Timing-Allow-Origin` headers to control the
visibility of a resource and metadata about the characteristics of the response's network traversal.
These "public" resources enable performance improvements like shared compression dictionaries, iff
they're requested in CORS mode. This requirement poses [some deployment challenges][public-static]
which might be addressed through mechanisms similar to those discussed above. For instance, 
resources hosted by `https://publicly-legible.example.site/` could allow user agents to assume
headers like those suggested in [Section 2.1.1 of Post-Spectre Web Development][post-spectre]:

```
Access-Control-Allow-Origin: *
Cross-Origin-Resource-Policy: cross-origin
Timing-Allow-Origin: *
Content-Security-Policy: sandbox
Cross-Origin-Opener-Policy: same-origin
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
```

[public-static]: https://github.com/whatwg/html/issues/8143
[post-spectre]: https://www.w3.org/TR/post-spectre-webdev/#static-subresources


Transport Security
------------------

Servers can deliver a `Strict-Transport-Security` with a response that helps user agents understand
that a given host (possibly including its subdomains) requires secure transport. This ensures that
users are protected against a variety of attacks, but it critically can only take effect after an
initial response is received and expires after a period of time, both of which leave windows of
opportunity for attackers.

Learning from Cookie prefixes, we could add a prefix to hosts in the form of a subdomain that would
give user agents a signal that plaintext protocols should be rejected. For example, if the leftmost
subdomain was `tls`, user agents might automatically upgrade from HTTP to HTTPS, just as they do
for hosts with HSTS assertions today. That is, a request to `http://tls.example.site` would be
transformed into a request for `https://tls.example.site` (probably by jamming another upgrade step
near the existing steps 5 and 6 or step 10 of Fetch's [Main Fetch][main]).

You could imagine additional, even more granular extensions to this concept. `tls1-3.example.site`
could reject older versions of the protocol, `tls-pq.example.site` could require post-quantum secure
key agreement, etc.

With the caveat that naming is hard, and `tls` might be too commonly used as a subdomain for us to
change its behavior, this _kind_ of approach might be both comprehensible to users and helpful to
developers.

[main]: https://fetch.spec.whatwg.org/#main-fetch


Other Ideas That Would Be Nice To Jam In Somehow
------------------------------------------------

*   Cross-Origin Isolation: `https://coi.example.site/`.

*   Credentiallessness: `https://no-storage.youtube.com/` as a generic implementation of
    `https://www.youtube-nocookie.com/`.

*   Servers, particularly CDNs, often deliver resources from versioned URLs that aim to treated as
    effectively static, forgoing cache revalidation to improve performance over time. Perhaps
    `https://static.example.site/` could force long cache lifetimes and reduce revalidation (a la
    `Cache-Control: immutable`.

Questions
=========

Hostnames? Ugh.
---------------

It's possible that we could shift some of the above suggestions to other portions of the URL. The
scheme is probably most flexible; you could imagine `isolated://example.site/`. This approach seems
somewhat well-suited to binary flags, like Strict Transport Security, requiring responses to be
signed or sandboxed, etc. This requires some heavy lifting with regard to standardization and
implementation in user agents and have substantial backwards-compatibility concerns as opposed to
hostname-based approaches, but it's certainly a plausible path to explore.

That said, schemes are less well-suited to assertions which require parameters. Public keys, for
instance, seem particularly poorly-suited to scheme-based assertion.

What about the combinations of properties we'd obviously want in the future?
----------------------------------------------------------------------------

It's likely, for instance, that CDNs which use versioned URLs might wish to enable an _a priori_
understanding of their resources as both public _and_ immutable. Some might also want to make those
assertions while _also_ asserting that their resources are signed with a given key.

We could support that to some extent by considering DNS labels in any position, rather than focusing
on the leftmost "prefix". That is, any ordering of subdomains in
`https://publicly-legible.immutable.tls.ed25519-L6HQJ5VDVCJKVK553NWPE44JISJXOOLA2SRSLMIF73SG532DATYQ.example.site`
could designate a server whose responses must be considered public, static, and signed.

That would be verbose, but potentially effective.

Alternatively, we could define bundles that make sense. For instance, it might make sense to
incorporate the transport security requirements as a baseline for the other prefixes we might
define. That is, `https://publicly-legible.example.site/` would also require TLS. Or
`https://public-and-static.example.site/` might incorporate the behaviors designated by both
`publicly-legible`, `static`, and `tls`.
