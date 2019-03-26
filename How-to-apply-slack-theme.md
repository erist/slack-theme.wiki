File Path
OSX: /Applications/Slack.app/Contents/Resources/app.asar.unpacked/src/static

1. Open ssb-interop.js
2. Add below codes at the last

document.addEventListener('DOMContentLoaded', function() {

    let tt__customCss = ``;
    $.ajax({
        url: 'https://raw.githubusercontent.com/erist/slack-theme/master/black.css',
        success: function(css) {
            $('<style></style>').appendTo('head').html(css + tt__customCss);
        }
    });
});
