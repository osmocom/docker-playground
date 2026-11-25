# https://www.gerritcodereview.com/support.html
# https://hub.docker.com/r/gerritcodereview/gerrit/tags
FROM gerritcodereview/gerrit:3.13.11

USER root
RUN yum -y install zip unzip patch

# Patch LoginForm.html (unpack and repack from gerrit.war)
ARG gerritwar="/var/gerrit/bin/gerrit.war"
ARG libopenid="WEB-INF/lib/com_google_gerrit_httpd_auth_openid_libopenid.jar"
ARG loginform="com/google/gerrit/httpd/auth/openid/LoginForm.html"
ARG highlightjs="polygerrit_ui/bower_components/highlightjs/highlight.min.js"
ARG grapp="polygerrit_ui/elements/gr-app.js"

RUN \
	unzip "$gerritwar" "$libopenid" "$highlightjs" "$grapp" && \
	unzip "$libopenid" "$loginform"

COPY add_osmocom.diff /tmp
RUN patch -p0 < /tmp/add_osmocom.diff

# TTCN-3 syntax highlighting
# Gerrit already maps *.ttcn{,3,pp} to text/x-ttcn (mime-types.properties),
# but the frontend has no highlight.js language for it.  Register the language
# in the bundled highlight.min.js and map text/x-ttcn to it in gr-app.js.
#
# highlightjs-ttcn3.min.js is ttcn3.js from https://gitea.osmocom.org/ttcn3/highlightjs-ttcn3
# To regenerate it, run `make` in a highlightjs-ttcn3.git checkout and copy the resulting
# highlightjs-ttcn3.min.js here.
COPY highlightjs-ttcn3.min.js /tmp
RUN \
	{ printf '\n'; cat /tmp/highlightjs-ttcn3.min.js; } >> "$highlightjs" && \
	sed -i 's|\["text/x-tcl","tcl"\]|&,["text/x-ttcn","ttcn3"]|' "$grapp" && \
	grep -q '\["text/x-ttcn","ttcn3"\]' "$grapp"

RUN \
	zip -u "$libopenid" "$loginform" && \
	zip -u "$gerritwar" "$libopenid" "$highlightjs" "$grapp"

USER gerrit

