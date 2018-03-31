**Example configuration**

```yaml
---
interval: 5
display: logging

data-sources:
  - source: rss
    url: https://weather-broker-cdn.api.bbci.co.uk/en/forecast/rss/3day/2643123

notifications:
  - title: Local Weather
    handler: text-handler

    filter-chain:
      - description: Keep messages about the weather
        type: message-contains-text
        text: weather
```