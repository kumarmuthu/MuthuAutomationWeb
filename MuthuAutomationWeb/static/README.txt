Files the pages load from the app itself, so they work with no internet.

app.css            The styles of all four pages (the Tailwind classes they use, nothing else).
socket.io.min.js   The Socket.IO browser file, version 4.7.x. ADD THIS FILE HERE.
                   Until it is here, the pages take it from the internet (cdnjs) and, with no
                   internet, show without live values. Any 4.x "socket.io.min.js" works, for
                   example the one in the Gold app's static folder, or
                   https://cdnjs.cloudflare.com/ajax/libs/socket.io/4.7.2/socket.io.min.js
