# Welcome to the assign-03 wiki! #

This is a simple application that allows users to choose how they are feeling from the options happy or sad

The app is hosted here https://peaceful-plains-14198.herokuapp.com/
And contains a Dockerfile for building

## To Build Using Docker ##
1. Make sure you have docker installed
2. Run this in your terminal <code>docker build . -t peter/happysad</code>
3. Then run this to start <code>docker run -p 8080:3000 -d peter/happysad</code>
4. Open your browser at <code>localhost:8080</code>