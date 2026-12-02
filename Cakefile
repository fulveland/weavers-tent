require "sweetbread"

task "start", "Build, watch, and serve.", ()->
  invoke "build"
  invoke "watch"
  invoke "serve"

# Pastes source/partials/name.html wherever a page says <!-- INCLUDE: name -->
includePartials = (html)->
  html.replace /<!-- INCLUDE: ([\w-]+) -->/g, (match, name)->
    read("source/partials/#{name}.html").trim()

task "build", "", ()->
  rm "public"

  compile "html", "source/**/*.html", (path)->
    return if path.includes "source/partials/"
    write replace(path, "source/": "public/"), includePartials read path

  compile "static", "source/**/*.!(html)", (path)->
    copy path, replace path, "source/": "public/"

task "watch", "Recompile on changes.", ()->
  watch "source", "build", reload

task "serve", "Spin up a live reloading server.", ()->
  serve "public"
