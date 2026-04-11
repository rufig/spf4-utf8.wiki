
The following steps had been performed in 2019

1. fix mixed or CRLF line endings in some files ([commit `948a0ff3`](https://github.com/rufig/spf4-utf8/commit/948a0ff3))
   - command: `find  -not -path './.git/*' -type f -exec enca -L russian --guess -e {} + | grep '/CRLF$' | cut -d ':' -f1 | xargs dos2unix`
2. auto-convert encoding to UTF-8 via enca ([commit `85982204`](https://github.com/rufig/spf4-utf8/commit/85982204))
   - command: `find  -not -path './.git/*' -type f -exec enconv -L russian --guess -x UTF-8 {} +`
   - command: `git ls-files --modified > ./change-encoding.list`
   - command: `cat ./change-encoding.list | grep -v '\.f$' | xargs -d '\n' grep -i -F -l 'windows-1251' > ./contains-charset.list`
3. fix encoding declaration in html/xml ([commit `5a431425`](https://github.com/rufig/spf4-utf8/commit/5a431425))
   - command: `xargs -a contains-charset.list -d '\n'  sed -i '0,/windows-1251/I s/windows-1251/UTF-8/I'`
   - `cp1251` in "devel/~ygrek/doc/fhlp/index.ru.htm" is fixed manually.
4. fix encoding declaration ASCII html/xml files ([commit `c9e5981e`](https://github.com/rufig/spf4-utf8/commit/c9e5981e))
   - command: `ag -l 'Windows-1251' | grep -ivP '(policy\.ru\.html|\.f)$' | xargs -d '\n'  sed -i '0,/windows-1251/I s/windows-1251/UTF-8/I'`
   - `cp1251` in "docs/HACKING.txt" is fixed manually.
5. changes in the policy ([commit `2366018a`](https://github.com/rufig/spf4-utf8/commit/2366018a))

**Note:** Spaces at the end of lines have not been removed.
