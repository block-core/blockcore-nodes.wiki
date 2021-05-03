To run the downloaded .zip package on your macOS, you need to ensure that there is executable permission on the main app file and that required libraries has been marked as trusted.

The Blockcore nodes is not signed with a certificate, so you must manually add trust on the files you download.

Create a new file named "launch.sh" inside your bin/publish folder, which is where the node files is located after downloading.

Replace "City.Node", with any of the other nodes.

```
sudo chmod +x City.Node
ls | xargs -I {} echo $(pwd)/{}|  xargs -I {} spctl --add --label "SOME_LABEL" {}
spctl --enable --label "SOME_LABEL"
echo "launching Blockcore Reference Node..."
$(pwd)/City.Node
```

In the future, this launch.sh will be included with all of the .zip download for Mac.

After you save the file, you can run it like this from a terminal:

```
sh launch.sh
```

You will need to enter your password to run operations as elevated administrator.