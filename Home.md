# rubyでmcmdを利用するライブラリ(開発中)

## install

`rake build`
`rake install`

## 必要なもの

c++ compiler

boost C++ library

lib2xml Library

### 利用例1

`require 'nysolmod'`

`xxx1 = NysolMOD.mcal({"i"=>"jp/0.csv","c"=>"left($s{date},6)","a"=>"month"}).mcut("f=month,ret_00_00").msum({"k"=>"month","f"=>"ret_00_00"})
`

`xxx1.run()`

### 利用例2

`require  "nysolmod"`

`para1 = {"i"=>"jp/0.csv","c"=>"left($s{date},6)","a"=>"month"}`

`para2 = {"f"=>"month,ret_00_00"}`

`para3 ={"k"=>"month","f"=>"ret_00_00","o"=>"rls0001"}`

`xxx1 = NysolMOD.mcal(para1).mcut(para2).msum(para3)`

`xxx1.run()`

### 利用例3

`require 'nysolmod'`

`xxx1 = NysolMOD.mcal({"i"=>"jp/0.csv","c"=>"left($s{date},6)","a"=>"month"}).mcut("f=month,ret_00_00").msum("k=month f=ret_00_00")`

`xxx2 = NysolMOD.mcal({"i"=>"jp/0.csv","c"=>"left($s{date},6)","a"=>"month"}).mcut("f=month,ret_00_00").mjoin({"k"=>"month","f"=>"ret_00_00:mret0000","m"=>xxx1})`

`xxx2.run()`

### 利用例4
`require 'nysolmod'`

`xxx1 = NysolMOD.mcal({"i"=>"xxxx.csv","c"=>"left($s{date},6)","a"=>"month"})`

`xxx2 = xxx1.msum({"k"=>"month","f"=>"val"})`

`xxx2.each{|x|	p x if x[6] == "201608" }`

### 利用例5
`require "nysolshSequence"`

`xxx = NysolShellSequence.new()`

`xxx.add(NysolMOD.mcal({"i"=>"jp/0.csv","c"=>"left($s{date},6)","a"=>"month"}) )`

`xxx.add(NysolMOD.mcut("f=month,ret_00_00") )`

`xxx.show()`

`rls = xxx.run()`

### 利用例6
`require "nysolmod"`

`ilists =Dir["jp/*.csv"]`

`olists = ilists.map{|v| v.sub(/^jp/,"jpr" )}`

`xxx1 = NysolMOD.mcal("c"=>"left($s{date},6)","a"=>"month")`

`xxx2 = xxx1.msum("k=month f=longShort")`

`xxx2.parallelrun(ilists,olists)`
