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

