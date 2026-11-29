# UCL Combinatorics Seminar

Jekyll source for the [UCL Combinatorics Seminar](https://uclcombinatoricsseminar.github.io/UCL_Combinatorics_Seminar/), migrated from the [original seminar repository](https://github.com/uclcombiseminar/uclcombiseminar.github.io).

## Publish with GitHub Pages

In the repository's **Settings → Pages**, select **Deploy from a branch**, then **main** and **/ (root)**. Save the settings. GitHub Pages builds the site from the source on each push to `main`.

## Update the seminar

- Add talks in `_posts/`. Copy an existing talk and name the new file `YYYY-MM-DD-speaker.md`, using the date of the talk.
- Edit `index.md` for venue and mailing list details.
- Edit `_includes/navigation.html` if the regular seminar time changes.

## Preview locally

With Ruby 3.3 and Bundler installed, run `bundle install` and then `bundle exec jekyll serve`. With Docker, run `docker compose up --build` instead. Open [the local preview](http://localhost:4000/UCL_Combinatorics_Seminar/).
