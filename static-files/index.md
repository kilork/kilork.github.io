---
layout: default
title: "static-files — bundle a website into your Rust binary"
---

<h1>static-files</h1>
<p class="meta">Static resources collected at build time, compiled in — with explicit framework and API compatibility.</p>

<img class="project-image" src="/assets/img/static-files.svg" alt="A static folder bundled by build.rs into generated.rs and compiled into the binary">

<p>
  Shipping a Rust server with a frontend usually means shipping two things: the
  binary and a directory of files it must find at runtime. This removes the second
  one. The files are read at build time, turned into Rust data and compiled in.
</p>

<p>
  It is not tied to one web framework, and it does not pretend that an upgrade is
  frictionless. Framework compatibility is in the crate version line; incompatible
  <code>static-files</code> API lines are explicit, additive Cargo features.
</p>

<h2>What changes for you</h2>

<ul>
  <li><strong>One artefact to deploy.</strong> No assets volume, no
    <code>--static-dir</code> flag, no "works locally, 404s in production".</li>
  <li><strong>No filesystem call per request.</strong> The bytes are already in the
    process, with their MIME type and modified time collected at build time.</li>
  <li><strong>Your frontend build runs in the same step.</strong>
    <code>NpmBuild</code> installs dependencies, runs <code>npm run build</code> (or
    yarn/pnpm) and turns the result into resources — <code>cargo build</code> is the
    whole pipeline. It skips work when nothing changed.</li>
  <li><strong>Rebuilds stay fast and ordered.</strong> Default features include
    <code>change-detection</code> and <code>sort</code>: touching a source file
    re-bundles, touching nothing does not, and generated order is deterministic.
    Filters and module splitting are available when a bundle gets large.</li>
  <li><strong>Use the framework you already have.</strong> The same
    <code>ResourceFiles::new("/", generate())</code> shape serves the resources from
    Actix Web, Axum, Rocket, Tide, Tower, Warp, Poem, Salvo and Ntex.</li>
  <li><strong>Upgrades are legible before they break.</strong> The integration crate
    version tracks the framework line, and incompatible core APIs sit behind named
    features instead of silently changing underneath you.</li>
</ul>

<h2 id="frameworks">One generated map, nine framework services</h2>

<img class="project-image" src="/assets/img/static-files-frameworks.svg" alt="A generated.rs resource map included by ResourceFiles and served by Actix Web, Axum, Rocket, Tide, Tower, Warp, Poem, Salvo and Ntex">

<p>
  <code>static-files</code> produces a resource map; the framework crates answer
  HTTP requests from it. Each integration lives in its own repository under the
  <a href="https://github.com/static-files-rs">static-files-rs organization</a>
  (except the original Actix Web crate, which predates it), so a framework upgrade
  does not force a core rewrite.
</p>

| Framework | Integration crate | Version line | Source |
|---|---|---|---|
| Actix Web 4 | [`actix-web-static-files`](https://crates.io/crates/actix-web-static-files) `4.1` | `actix-web` 4.x | [kilork/actix-web-static-files](https://github.com/kilork/actix-web-static-files) |
| Actix Web 4 (alias) | [`static-files-actix-web`](https://crates.io/crates/static-files-actix-web) `4.0` | `actix-web` 4.x | [static-files-rs/static-files-actix-web](https://github.com/static-files-rs/static-files-actix-web) |
| Axum 0.8 | [`static-files-axum`](https://crates.io/crates/static-files-axum) `0.8` | `axum` 0.8.x | [static-files-rs/static-files-axum](https://github.com/static-files-rs/static-files-axum) |
| Rocket 0.5 | [`static-files-rocket`](https://crates.io/crates/static-files-rocket) `0.5` | `rocket` 0.5.x | [static-files-rs/static-files-rocket](https://github.com/static-files-rs/static-files-rocket) |
| Tide 0.16 | [`static-files-tide`](https://crates.io/crates/static-files-tide) `0.16` | `tide` 0.16.x | [static-files-rs/static-files-tide](https://github.com/static-files-rs/static-files-tide) |
| Tower 0.5 | [`static-files-tower`](https://crates.io/crates/static-files-tower) `0.5` | `tower` 0.5.x | [static-files-rs/static-files-tower](https://github.com/static-files-rs/static-files-tower) |
| Warp 0.4 | [`static-files-warp`](https://crates.io/crates/static-files-warp) `0.4` | `warp` 0.4.x | [static-files-rs/static-files-warp](https://github.com/static-files-rs/static-files-warp) |
| Poem 3.1 | [`static-files-poem`](https://crates.io/crates/static-files-poem) `3.1` | `poem` 3.1.x | [static-files-rs/static-files-poem](https://github.com/static-files-rs/static-files-poem) |
| Salvo 1.3 | [`static-files-salvo`](https://crates.io/crates/static-files-salvo) `1.3` | `salvo` 1.3.x | [static-files-rs/static-files-salvo](https://github.com/static-files-rs/static-files-salvo) |
| Ntex 4.13 | [`static-files-ntex`](https://crates.io/crates/static-files-ntex) `4.13` | `ntex` 4.13.x | [static-files-rs/static-files-ntex](https://github.com/static-files-rs/static-files-ntex) |

<h2>Compatibility is part of the version</h2>

<p>
  There are two independent kinds of breakage to keep straight, and they have two
  separate mechanisms:
</p>

<ul>
  <li><strong>Framework upgrades live in the crate version line.</strong>
    <code>static-files-axum</code> <code>0.8.x</code> is for <code>axum</code>
    <code>0.8.x</code>; <code>static-files-ntex</code> <code>4.13.x</code> is for
    <code>ntex</code> <code>4.13.x</code>. You can read the compatible pairing
    directly in <code>Cargo.toml</code>.</li>
  <li><strong><code>static-files</code> API lines are additive Cargo features.</strong>
    The supported core lines are <code>static-files-02</code> (legacy) and
    <code>static-files-03</code>. New integrations default to
    <code>static-files-03</code> and keep <code>static-files-02</code> available as
    an optional feature. The original
    <code>actix-web-static-files</code> crate keeps its legacy default for
    backwards compatibility and lets you opt into <code>static-files-03</code>; the
    <code>static-files-actix-web</code> alias defaults to
    <code>static-files-03</code>.</li>
</ul>

<figure class="code" data-file="Cargo.toml"><pre><code class="language-toml">[dependencies]
# default: static-files-03
static-files-axum = "0.8"

# for the legacy 0.2 API instead, disable defaults and name the feature:
# static-files-axum = { version = "0.8", default-features = false, features = ["static-files-02"] }

# the original Actix Web crate keeps 0.2 as its default; opt into 0.3:
# actix-web-static-files = { version = "4.1", features = ["static-files-03"] }</code></pre></figure>

<p>
  Adding support for a new incompatible core line is an additive operation: a new
  feature and implementation module. Changing the default or removing a line is a
  breaking crate version change, which is what the semver number is supposed to
  mean. Each integration builds and exercises its supported feature combinations,
  and every repository includes a runnable demo, so supported pairings are
  exercised rather than assumed.
</p>

<h2>Getting it</h2>

<p>
  Put your files in <code>static/</code>, add <code>static-files</code> as both a
  build and a runtime dependency, and include the generated file. This example uses
  Axum; the other frameworks follow the same shape.
</p>

<figure class="code" data-file="Cargo.toml"><pre><code class="language-toml">[build-dependencies]
static-files = "0.3"

[dependencies]
axum = "0.8"
static-files = "0.3"
static-files-axum = "0.8"
tokio = { version = "1", features = ["macros", "net", "rt-multi-thread"] }</code></pre></figure>

<figure class="code" data-file="build.rs"><pre><code class="language-rust">use static_files::resource_dir;

fn main() -&gt; std::io::Result&lt;()&gt; {
    resource_dir("./static").build()
}</code></pre></figure>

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

<p>If a frontend toolchain has to run first:</p>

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
  <code>ResourceDir</code> also supports <code>with_filter</code>,
  <code>with_generated_filename</code>, <code>with_generated_fn</code>,
  <code>with_module_name</code> and <code>with_count_per_module</code> when you
  want to control what gets embedded or split the generated code.
</p>

<h2>What the server actually does</h2>

<ul>
  <li><strong>Serves bytes from memory</strong> with the MIME type guessed from the
    file extension at build time.</li>
  <li><strong>Supports conditional requests.</strong> Each response carries an
    ETag derived from content length and modified time; <code>If-None-Match</code>
    gets <code>304 Not Modified</code> with an empty body, and a failing
    <code>If-Match</code> gets <code>412 Precondition Failed</code>. Weak validators
    are accepted for <code>If-None-Match</code>.</li>
  <li><strong>Answers GET and HEAD only.</strong> Other methods get
    <code>405 Method Not Allowed</code> with <code>Allow: GET, HEAD</code>.</li>
  <li><strong>Handles directories and SPAs.</strong> <code>/</code> and directory
    paths resolve to <code>index.html</code>; call
    <code>resolve_not_found_to_root()</code> or
    <code>resolve_not_found_to("app.html")</code> to route unknown paths to a
    frontend entry point, or <code>do_not_resolve_defaults()</code> to turn
    directory resolution off.</li>
  <li><strong>Normalizes request paths safely.</strong> Percent-encoding is decoded,
    <code>..</code> segments pop, query strings are ignored, and hidden
    dot-prefixed segments, <code>*</code> segments and invalid percent-encoding are
    rejected with <code>400 Bad Request</code>.</li>
</ul>

<h2>Proof</h2>

<p>
  As of December 2026, crates.io reports <strong>1,734,698 downloads</strong> for
  <a href="https://crates.io/crates/static-files">static-files</a> and
  <strong>768,818</strong> for
  <a href="https://crates.io/crates/actix-web-static-files">actix-web-static-files</a>
  — roughly <strong>492,000 between them in the last 90 days</strong>. That is a
  lot of builds that no longer ship an assets directory.
</p>

<p>
  Every integration repository includes a self-contained demo under
  <code>examples/demo</code> with <code>build.rs</code>, embedded assets, an SPA
  fallback and HTTP checks for methods and conditional requests. Each demo builds
  an actual server executable; they are not isolated snippets.
</p>

<h2>Where to look</h2>

<p>
  <a href="https://github.com/static-files-rs/static-files">core source</a> &middot;
  <a href="https://crates.io/crates/static-files">core crate</a> &middot;
  <a href="https://docs.rs/static-files">core docs</a> &middot;
  <a href="/blog/2026/12/17/static-files-one-rust-binary-nine-frameworks.html">article: one binary, nine frameworks</a>
</p>

<p class="links"><a href="/projects/">All projects</a></p>
