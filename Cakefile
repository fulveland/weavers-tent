require "sweetbread"

task "start", "Build, watch, and serve.", ()->
  invoke "build"
  invoke "watch"
  invoke "serve"

# Pastes source/partials/name.html wherever a page says <!-- INCLUDE: name -->
# Partials can include other partials, so keep going until none are left.
includePartials = (html)->
  for pass in [1..5]
    return html unless /<!-- INCLUDE: [\w-]+ -->/.test html
    html = html.replace /<!-- INCLUDE: ([\w-]+) -->/g, (match, name)->
      partial = read "source/partials/#{name}.html"
      throw new Error "No partial called #{name}" unless partial?
      partial.trim()
  throw new Error "INCLUDE markers still left after 5 passes (a partial may include itself)"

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
