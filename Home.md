Welcome to the ref wiki!


require 'open-uri'

src = "http://www.nishitokyo.ed.jp/j-meihou/index.html"
src = "http://www.nishitokyo.ed.jp/j-meihou/allNewsList.html"
open(src, "rb", proxy: "http://192.168.240.60:8080") do |html|
  html.each_line do |line|
    line = line.encode("UTF-8", "Shift_JIS")
    if line =~ /<span class="date">(.*?)<\/span>.*<a href="(.*)">(.*)<\/a>/
      date = $1
      url  = $2
      title = $3
#      puts "#{date} #{title} (#{url})" if date =~ /2021年2月/
      puts "#{date} #{title} (#{url})" if title =~ /（1年生）/
    end
  end
end


> start: meihou_hp.rb (16:29:38)
2021年6月14日 「ついに完成!!学年目標」を掲載しました。（1年生） (/j-meihou/life/seikatsu/R3/j20210611174755176.html)
2021年6月12日 月曜1時間目の様子（1年生） (/j-meihou/life/seikatsu/R3/20210607120511179.html)
2021年6月10日 ある日の廊下にて（1年生） (/j-meihou/life/seikatsu/R3/20210603174206405.html)
2021年6月7日 技能教科特集（1年生） (/j-meihou/life/seikatsu/R3/20210512093735843.html)
2021年5月31日 「家からMEETしてみませんか？」を掲載しました。（1年生） (/j-meihou/life/seikatsu/R3/20210525110505774.html)
2021年5月30日 「学年練習、2日目！その2」を掲載しました。（1年生） (/j-meihou/life/seikatsu/R3/20210526143546223.html)
2021年5月28日 「学年練習、2日目！その1」を掲載しました。（1年生） (/j-meihou/life/seikatsu/R3/20210526141908749.html)
2021年5月27日 「運動会（目標）へ全力疾走！」を掲載しました。（1年生） (/j-meihou/life/seikatsu/R3/20210524123404742.html)
2021年5月26日 「運動会へ走り出す！」を掲載しました。（1年生） (/j-meihou/life/seikatsu/R3/20210524121801787.html)
2021年5月25日 「リーダーを選ぼう！」を掲載しました。（1年生） (/j-meihou/life/seikatsu/R3/20210524115041955.html)
2021年5月19日 運動会の主役（1年生） (/j-meihou/life/seikatsu/R3/20210517091021260.html)
2021年5月17日 考え議論する道徳の実践（1年生） (/j-meihou/life/seikatsu/R3/20210514144042086.html)
2021年5月15日 初めての定期考査（1年生） (/j-meihou/life/seikatsu/R3/j20210514142520595.html)
2021年5月14日 委員会活動（1年生） (/j-meihou/life/seikatsu/R3/20210512092624054.html)
2021年5月13日 復習確認テストに向けて（1年生） (/j-meihou/life/seikatsu/R3/20210511194041513.html)
2021年5月9日 「あっという間の1ヶ月」を掲載しました。（1年生） (/j-meihou/life/seikatsu/R3/20210430174446117.html)
2021年5月2日 学年集会の様子（1年生） (/j-meihou/life/seikatsu/R3/20210428192345239.html)
2021年5月1日 日常の風景（1年生） (/j-meihou/life/seikatsu/R3/20210428130516757.html)
2021年4月28日 ClassroomでMeetデビュー（1年生） (/j-meihou/life/seikatsu/R3/20210423165642211.html)
2021年4月27日 日常の風景（1年生） (/j-meihou/life/seikatsu/R3/20210423164122511.html)
2021年4月26日 タブレットを使えるようになるためには・・・（1年生） (/j-meihou/life/seikatsu/R3/20210421192258681.html)
2021年4月24日 人権教育（1年生） (/j-meihou/life/seikatsu/R3/20210421190610092.html)
2021年4月22日 学校図書館オリエンテーション（1年生） (/j-meihou/life/seikatsu/R3/20210418102549044.html)
2021年4月21日 「体験！タブレットの巻」を掲載しました。（1年生） (/j-meihou/life/seikatsu/R3/20210418104806519.html)
2021年4月18日 「みんなで楽しく！学年レク」を掲載しました。（1年生） (/j-meihou/life/seikatsu/R3/20210413195348660.html)
2021年4月16日 新入生オリエンテーションを実施（1年生） (/j-meihou/life/seikatsu/R3/20210412193636948.html)
2021年4月12日 集団行動の練習（1年生） (/j-meihou/life/seikatsu/R3/20210408185552022.html)
2021年3月29日 クラスアート完成!!（1年生） (/j-meihou/life/seikatsu/R2/j-meihoucr20210322.html)
2021年3月11日 「クラスアート製作4」を掲載しました。（1年生） (/j-meihou/life/seikatsu/R2/j-meihoucr202103081.html)
> end  : meihou_hp.rb (16:29:42)

