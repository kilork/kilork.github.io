---
layout: post
title: "static-files: one Rust binary, nine frameworks"
date: 2026-12-17
---

<p>
  A Rust web service with a frontend usually ships as two things: the binary and a
  directory of files it has to find at runtime. That second thing is where "works
  locally, 404s in production" comes from — a missing volume mount, a wrong working
  directory, a Docker image that copied the assets somewhere else.
</p>

<p>
  <a href="https://crates.io/crates/static-files">static-files</a> removes the
  second artefact. You point <code>build.rs</code> at a folder, the files become
  Rust data, and the compiler puts them in the executable. At request time the
  bytes are already in memory; there is no filesystem lookup and no path to
  configure.
</p>

<p>
  This is not a new idea that needs a proof of concept. As of December 2026,
  crates.io reports <strong>1,734,698 downloads</strong> for
  <code>static-files</code> and <strong>768,818</strong> for
  <a href="https://crates.io/crates/actix-web-static-files">actix-web-static-files</a>
  — about <strong>492,000 between them in the last 90 days</strong>.
</p>

<img class="project-image" src="/assets/img/static-files-frameworks.svg" alt="One generated resource map included by ResourceFiles and served by nine Rust web frameworks">

<h2>What the build does</h2>

<p>
  The core crate has one job: turn a directory into a resource map at build time.
  A minimal setup is a <code>build.rs</code> and an <code>include!</code>:
</p>

<figure class="code" data-file="build.rs"><pre><code class="language-rust">use static_files::resource_dir;

fn main() -&gt; std::io::Result&lt;()&gt; {
    resource_dir("./static").build()
}</code></pre></figure>

<figure class="code" data-file="src/main.rs"><pre><code class="language-rust">include!(concat!(env!("OUT_DIR"), "/generated.rs"));

fn main() -&gt; std::io::Result&lt;()&gt; {
    let resources = generate(); // index.html, app.js, … as static bytes
    // hand resources to your framework integration
    Ok(())
}</code></pre></figure>

<p>
  Default features include <code>change-detection</code> and <code>sort</code>:
  touching a source file re-runs the collection, touching nothing does not, and
  output order is deterministic. When the frontend needs a build step,
  <code>NpmBuild</code> runs npm, yarn or pnpm and hands the output to the same
  resource collector:
</p>

<figure class="code" data-file="build.rs"><pre><code class="language-rust">use static_files::NpmBuild;

fn main() -&gt; std::io::Result&lt;()&gt; {
    NpmBuild::new("web")
        .install()?
        .run("build")?
        .target("web/dist")
        .to_resource_dir()
        .build()
}</code></pre></figure>

<p>
  For larger bundles, <code>ResourceDir</code> can filter files, rename the
  generated function or filename, and split generated resources across modules
  with <code>with_count_per_module</code>. The output is ordinary Rust source in
  <code>OUT_DIR</code>, so it compiles with the rest of your crate and does not
  need a runtime proc macro or an asset directory in the image.
</p>

<h2>The part that usually goes wrong: upgrades</h2>

<p>
  Embedding the files is easy. Keeping the integration useful after a framework
  upgrade is the hard part. A framework crate and the core <code>static-files</code>
  crate can both make incompatible changes, independently: Axum may move from one
  minor line to the next, and <code>static-files</code> itself has had a 0.2 and a
  0.3 API.
</p>

<p>
  If those two kinds of change are collapsed into one dependency decision, an
  upgrade either silently changes the API under you or forces you to update the
  framework and the core crate at the same time. The version number stops telling
  you which pairing is valid.
</p>

<p>
  <code>static-files</code> keeps the two axes separate:
</p>

<ul>
  <li><strong>The integration crate version tracks the framework line.</strong>
    <code>static-files-axum</code> <code>0.8.x</code> is built for
    <code>axum</code> <code>0.8.x</code>;
    <code>static-files-ntex</code> <code>4.13.x</code> is built for
    <code>ntex</code> <code>4.13.x</code>. The compatible pairing is visible in
    <code>Cargo.toml</code> before you compile.</li>
  <li><strong>Incompatible core API lines are additive Cargo features.</strong>
    <code>static-files-02</code> and <code>static-files-03</code> are explicit
    features, not hidden behaviour. New integrations default to
    <code>static-files-03</code> and keep <code>static-files-02</code> as an
    optional legacy feature. <code>actix-web-static-files</code> keeps its legacy
    <code>static-files-02</code> default for existing users and enables
    <code>static-files-03</code> when asked; the
    <code>static-files-actix-web</code> alias defaults to
    <code>static-files-03</code>.</li>
</ul>

<p>
  Adding support for the next incompatible core line is additive: another feature
  and another implementation module. Changing the default or removing a supported
  line is a breaking crate version change. That is what semver is for, and it can
  be checked in CI and read by tools rather than remembered from release notes.
</p>

<figure class="code" data-file="Cargo.toml"><pre><code class="language-toml">[dependencies]
# default: static-files 0.3 API
static-files-axum = "0.8"

# legacy core API, selected explicitly:
# static-files-axum = { version = "0.8", default-features = false, features = ["static-files-02"] }

# the original Actix crate keeps 0.2 as its default; opt into 0.3:
# actix-web-static-files = { version = "4.1", features = ["static-files-03"] }</code></pre></figure>

<p>
  The integrations available today are
  <a href="https://crates.io/crates/actix-web-static-files">actix-web-static-files</a>
  (plus the <a href="https://crates.io/crates/static-files-actix-web">static-files-actix-web</a>
  alias), <a href="https://crates.io/crates/static-files-axum">static-files-axum</a>,
  <a href="https://crates.io/crates/static-files-rocket">static-files-rocket</a>,
  <a href="https://crates.io/crates/static-files-tide">static-files-tide</a>,
  <a href="https://crates.io/crates/static-files-tower">static-files-tower</a>,
  <a href="https://crates.io/crates/static-files-warp">static-files-warp</a>,
  <a href="https://crates.io/crates/static-files-poem">static-files-poem</a>,
  <a href="https://crates.io/crates/static-files-salvo">static-files-salvo</a> and
  <a href="https://crates.io/crates/static-files-ntex">static-files-ntex</a>.
  Each has a runnable <code>examples/demo</code> server in its repository, and
  each is built and tested against its supported feature combinations.
</p>

<h2>What the serving side does</h2>

<p>
  An integration is more than returning a <code>&amp;[u8]</code>. The framework
  crates answer requests the way a browser and a single-page router expect:
</p>

<ul>
  <li><strong>Correct metadata from memory.</strong> MIME type is collected at
    build time, and each response carries an ETag built from the content length and
    modified time.</li>
  <li><strong>Conditional requests.</strong> <code>If-None-Match</code> returns
    <code>304 Not Modified</code> with an empty body; a failing
    <code>If-Match</code> returns <code>412 Precondition Failed</code>.</li>
  <li><strong>Method discipline.</strong> GET and HEAD are served; other methods get
    <code>405 Method Not Allowed</code> with <code>Allow: GET, HEAD</code>.</li>
  <li><strong>Index and SPA fallback.</strong> Directory paths resolve to
    <code>index.html</code>. <code>resolve_not_found_to_root()</code> or
    <code>resolve_not_found_to("app.html")</code> handles client-side routes;
    <code>do_not_resolve_defaults()</code> turns directory lookup off.</li>
  <li><strong>Safe path handling.</strong> Percent-encoding is decoded, <code>..</code>
    segments are resolved, query strings are ignored, and hidden dot-prefixed
    segments, <code>*</code> segments and malformed percent-encoding are rejected
    with <code>400 Bad Request</code>.</li>
</ul>

<p>
  The newer integrations share a versioned compatibility layer that serves both the
  0.2 and 0.3 resource shapes. That is why switching core API lines is one feature
  flag instead of a fork. The original Actix Web crate exposes the same explicit
  <code>static-files-03</code> feature while keeping its existing implementation
  and legacy default.
</p>

<h2>Try it</h2>

<p>
  Put <code>static/</code> next to <code>Cargo.toml</code>, add the core crate as a
  build and runtime dependency plus the integration for your framework:
</p>

<figure class="code" data-file="Cargo.toml"><pre><code class="language-toml">[build-dependencies]
static-files = "0.3"

[dependencies]
axum = "0.8"
static-files = "0.3"
static-files-axum = "0.8"
tokio = { version = "1", features = ["macros", "net", "rt-multi-thread"] }</code></pre></figure>

<figure class="code" data-file="src/main.rs"><pre><code class="language-rust">use axum::Router;
use static_files_axum::ResourceFiles;

include!(concat!(env!("OUT_DIR"), "/generated.rs"));

#[tokio::main]
async fn main() -&gt; Result&lt;(), Box&lt;dyn std::error::Error&gt;&gt; {
    let app = Router::new()
        .fallback_service(ResourceFiles::new("/", generate()).resolve_not_found_to_root());

    let listener = tokio::net::TcpListener::bind("0.0.0.0:8080").await?;
    axum::serve(listener, app).await?;
    Ok(())
}</code></pre></figure>

<p>
  That is the whole deployment: one binary, no <code>static/</code> directory to
  mount, no runtime path option. If the generated file is already built, shipping
  the new frontend is a normal release of the server.
</p>

<h2>When not to use it</h2>

<p>
  Embedding is the wrong tool if the assets change without rebuilding the binary,
  or if the binary size budget cannot absorb the site. Those are normal reasons to
  serve from disk or a CDN. The sweet spot is a service whose frontend version is
  part of the server release and whose deployment gets simpler when there is only
  one artifact to move.
</p>

<p>
  The full notes, framework table and compatibility details are on the
  <a href="/static-files/">static-files project page</a>. Source, issues and
  examples are under the
  <a href="https://github.com/static-files-rs">static-files-rs organization</a>.
</p>
