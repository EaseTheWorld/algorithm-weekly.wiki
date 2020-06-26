# Generalize it before publish to market
- include [keyword], excluding [keyword]\(url\)
  "\[.+?\](?!\(.*\))"
  the range is explicit, so I can convert multiple keyword with re.finditer()
- start with prefix, excluding the first case
  "(?<=^prefix)[^\[\]]+$"