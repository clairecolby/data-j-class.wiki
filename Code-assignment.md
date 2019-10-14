import urllib2, csv: import the data from urllib2 as a csv file 
from bs4 import BeautifulSoup: show the data as a nested object 
outfile = open('jaildata.csv', 'w'): open the jail data 
writer = csv.writer(outfile): write the jail data as a csv 

url = 'https://report.boonecountymo.org/mrcjava/servlet/SH01_MP.I00290s?max_rows=500': pull the data from this address 
html = urllib2.urlopen(url).read(): and move it here 

soup = BeautifulSoup(html, "html.parser"): run the "three sisters" code to create an object 

tbody = soup.find('tbody', {'class': 'stripe'}): convert the website into readable html code 

rows = tbody.find_all('tr'):pull all data, format to rows 

for row in rows:

    cells = row.find_all('td') use all data 

    data = []
    for cell in cells:
        data.append(cell.text.encode('utf-8')) pull data 

    writer.writerow(data): create a table with this data 