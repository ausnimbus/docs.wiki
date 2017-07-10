# Converting asciidoctor to markdown

```sh
asciidoctor -b docbook $file.adoc -o foobar.docbook
pandoc -f docbook foobar.docbook -t markdown_github -o $file.md
rm foobar.docbook

cat $file.md > ../../docs.wiki/DeveloperGuide/$file.md
```
