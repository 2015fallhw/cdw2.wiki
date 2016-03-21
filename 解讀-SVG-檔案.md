from xml.dom import minidom

# 利用 minidom 解讀 svg 檔案
doc = minidom.parse(svg_file)
# 設法取得 svg 檔案的長與寬
width = int([path.getAttribute('width') for path
             in doc.getElementsByTagName('svg')][0])

height = int([path.getAttribute('height') for path
              in doc.getElementsByTagName('svg')][0])
# 取得 svg 的路徑字串
path_strings = [path.getAttribute('d') for path
                in doc.getElementsByTagName('path')]

doc.unlink()