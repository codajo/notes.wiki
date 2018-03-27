`(Get-Content test.txt) | ForEach-Object { $_ -replace "foo", "bar" } | Set-Content test2.txt`
`powershell -Command "(gc myFile.txt) -replace 'foo', 'bar' | sc myFile.txt`


From https://stackoverflow.com/questions/60034/how-can-you-find-and-replace-text-in-a-file-using-the-windows-command-line-envir?noredirect=1&lq=1 :

Beware, this command may also transcode the file to Unicode encoding. You can manually specify the encoding by adding -encoding ASCII or UTF8 or whatever is needed. Also beware, if you target UTF8, it may introduce a Byte Order Mark at the beginning of the file that did not appear in the original. – Wyck Mar 28 '14 at 17:23
41
@Wyck It took me a while to figure out where to put -encoding ASCII. For anyone needing it in the future, it would be Out-File -encoding ASCII myFile.txt


Beware that the replace token ('foo' in this case) is treated as a regular expression. If you have any special characters there ( I had [ ] ), you need to prepend them with a \ (backslash). – J W Mar 3 '16 at 16:11
3
To escape special characters, one can also use 'foo-bar' (apostrophes) in the regular expression. – pepan Mar 10 '16 at 14:04
On a single file with close to 40.000 lines, performance was really good. Thanks for a great answer! – carlossierra Mar 15 '17 at 20:18