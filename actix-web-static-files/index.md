---
layout: default
title: "actix-web-static-files — serve embedded files from actix-web"
---

<h1>actix-web-static-files</h1>
<p class="meta">The actix-web side of <a href="/static-files/">static-files</a>.</p>

<img class="project-image" src="/assets/img/actix-web-static-files.svg" alt="A browser requesting app.js from an actix-web app, answered from embedded bytes">

<p>
  Once the frontend is inside the binary, something has to answer requests for it.
  This is that something: one service that serves the bundled resources, with the
  content type and cache behaviour a browser expects.
</p>

<h2>What changes for you</h2>

<ul>
  <li><strong>One line in your app.</strong>
    <code>ResourceFiles::new("/", generate())</code> and the whole site is served.</li>
  <li><strong>Answers come from memory.</strong> No <code>open()</code>, no path
    traversal question, no missing-file case to handle.</li>
  <li><strong>Cache and method handling come with it.</strong> Responses carry an
    ETag; <code>If-None-Match</code> gets <code>304</code>, a failing
    <code>If-Match</code> gets <code>412</code>, and only GET and HEAD are allowed.</li>
  <li><strong>Single-page apps work.</strong> Add
    <code>.resolve_not_found_to_root()</code> and a path that is not a file falls
    back to <code>index.html</code>, so an Angular-style router deep link opens
    instead of 404ing.</li>
  <li><strong>The rest of actix-web is untouched.</strong> Your API routes keep their
    own scope; the static service only takes what is left.</li>
  <li><strong>Upgrades are explicit.</strong> <code>static-files-03</code> is the
    0.3 API feature; the crate keeps <code>static-files-02</code> as its legacy
    default so existing projects are not forced onto a new API. The
    <a href="https://github.com/static-files-rs/static-files-actix-web">static-files-actix-web</a>
    alias defaults to <code>static-files-03</code>.</li>
</ul>

<h2>Getting it</h2>

<figure class="code" data-file="Cargo.toml"><pre><code class="language-toml">[dependencies]
actix-web-static-files = { version = "4.1", features = ["static-files-03"] }
static-files = "0.3"</code></pre></figure>

<figure class="code" data-file="build.rs"><pre><code class="language-rust">use static_files::resource_dir;

fn main() -&gt; std::io::Result&lt;()&gt; {
    resource_dir("./static").build()
}</code></pre></figure>

<figure class="code" data-file="src/main.rs"><pre><code class="language-rust">use actix_web::{App, HttpServer};
use actix_web_static_files::ResourceFiles;

include!(concat!(env!("OUT_DIR"), "/generated.rs"));

#[actix_web::main]
async fn main() -&gt; std::io::Result&lt;()&gt; {
    HttpServer::new(|| {
        let generated = generate();
        App::new().service(
            ResourceFiles::new("/", generated).resolve_not_found_to_root(),
        )
    })
    .bind("127.0.0.1:8081")?
    .run()
    .await
}</code></pre></figure>

<p>
  The underlying crate drives npm, yarn or pnpm through <code>NpmBuild</code>, so
  the frontend build is part of <code>cargo build</code>. You can also
  <code>cargo add static-files-actix-web</code> if you want the alias whose
  default is the <code>static-files</code> 0.3 API.
</p>

<p>
  There are
  <a href="https://github.com/kilork/actix-web-static-files-examples">examples</a>
  for a plain folder, a webpack build and an Angular router, and a
  <a href="https://github.com/kilork/actix-web-static-files-bench">benchmark</a> for
  the serving overhead.
</p>

<h2>Where to look</h2>

<p>
  <a href="https://github.com/kilork/actix-web-static-files">source</a> &middot;
  <a href="https://crates.io/crates/actix-web-static-files">crate</a> &middot;
  <a href="https://docs.rs/actix-web-static-files">docs</a> &middot;
  <a href="https://github.com/static-files-rs/static-files-actix-web">alias source</a>
</p>

<p class="links"><a href="/projects/">All projects</a></p>
