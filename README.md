# Data_Science_Web_Scraping


## Web Scraping in Stocks of tesla and gamestop


### Tesla scrapig
```
tesla=yf.Ticker("TSLA")
tesla_data=tesla.history(period="max")
tesla_data.reset_index(inplace=True)
tesla_data.head()
url="https://cf-courses-data.s3.us.cloud-object-storage.appdomain.cloud/IBMDeveloperSkillsNetwork-PY0220EN-SkillsNetwork/labs/project/revenue.htm"
html_data=requests.get(url).text
soup=BeautifulSoup(html_data,"html.parser")
tables=pd.read_html(html_data)
tesla_revenue=tables[1]
tesla_revenue.columns=['Date','Revenue']
tesla_revenue.head()
tesla_revenue["Revenue"] = tesla_revenue['Revenue'].str.replace(',|\$',"",regex=True)
tesla_revenue.dropna(inplace=True)

tesla_revenue = tesla_revenue[tesla_revenue['Revenue'] != ""]
tesla_revenue.tail()
```
### Game Stop Scraping
```
gamestop=yf.Ticker("GME")
gme_data=gamestop.history(period="max")
gme_data.reset_index(inplace=True)
gme_data.head()
url="https://cf-courses-data.s3.us.cloud-object-storage.appdomain.cloud/IBMDeveloperSkillsNetwork-PY0220EN-SkillsNetwork/labs/project/stock.html"
html_data_2=requests.get(url).text
soup=BeautifulSoup(html_data_2,"html.parser")
table=pd.read_html(html_data_2)
gme_revenue=table[1]
gme_revenue.columns=['Date','Revenue']
gme_revenue["Revenue"] = gme_revenue['Revenue'].str.replace(',|\$',"",regex=True)
gme_revenue.dropna(inplace=True)
gme_revenue = gme_revenue[gme_revenue['Revenue'] != ""]
gme_revenue.tail()
```

### Tesla plot
```
def make_graph(stock_data, revenue_data, stock):
    fig = make_subplots(rows=2, cols=1, shared_xaxes=True, subplot_titles=("Historical Share Price", "Historical Revenue"), vertical_spacing = .3)
    stock_data_specific = stock_data[stock_data.Date <= '2021-06-14']
    revenue_data_specific = revenue_data[revenue_data.Date <= '2021-04-30']
    fig.add_trace(go.Scatter(x=pd.to_datetime(stock_data_specific.Date, infer_datetime_format=True), y=stock_data_specific.Close.astype("float"), name="Share Price"), row=1, col=1)
    fig.add_trace(go.Scatter(x=pd.to_datetime(revenue_data_specific.Date, infer_datetime_format=True), y=revenue_data_specific.Revenue.astype("float"), name="Revenue"), row=2, col=1)
    fig.update_xaxes(title_text="Date", row=1, col=1)
    fig.update_xaxes(title_text="Date", row=2, col=1)
    fig.update_yaxes(title_text="Price ($US)", row=1, col=1)
    fig.update_yaxes(title_text="Revenue ($US Millions)", row=2, col=1)
    fig.update_layout(showlegend=False,
    height=900,
    title=stock,
    xaxis_rangeslider_visible=True)
    fig.show()
    from IPython.display import display, HTML
    fig_html = fig.to_html()
    display(HTML(fig_html))
make_graph(tesla_data, tesla_revenue, 'Tesla')
```

### Game Stop plot
```
make_graph(gme_data, gme_revenue, 'GameStop')
```

## Results

<img width="1374" height="723" alt="Screenshot 2025-09-19 122450" src="https://github.com/user-attachments/assets/59c113c4-1020-4953-8745-2c7723419f9a" />
<img width="1330" height="342" alt="Screenshot 2025-09-19 124044" src="https://github.com/user-attachments/assets/6b082364-ff14-4193-bcdd-72ec251765ba" />
<img width="1373" height="730" alt="Screenshot 2025-09-19 124303" src="https://github.com/user-attachments/assets/eba41a4b-d31e-4e67-9e95-31c0cb8ae390" />
<img width="1377" height="339" alt="Screenshot 2025-09-19 124853" src="https://github.com/user-attachments/assets/f0d0b00c-3d0f-45b6-9e79-2ecece0fa43e" />
