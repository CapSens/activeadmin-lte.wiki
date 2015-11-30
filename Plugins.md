# Plugins
> Helpers you can use to generate **plugins** in your pages.

> To render result of helper in page, all **helpers** method should be imbriced in *Active Admin Arbre compenent* ( **para** or **div** or **text_node**) or **active admin DSL** method.

> **Nb**: **text_node** don't take a block

### Chart Js
> Generate chart JS graphs is our pages.
#### line chart
```ruby
# labels is array contains all labels of graph
# options is hash and contains graph #id, #width, #height
# datasets is collection of dataset
# dataset is objet you can use OpenStruct and attributes must be:
# -label: Label of dataset
# - data: collection of value. ex: [12, 124, 13, ...]
```
```ruby
div do
  labels = %w(Janvier February March April May June July)
  options = {id: 'investChart', widht: 400}
  datasets = (0..2).map do |i|
    OpenStruct.new(label: "My #{i} dataset", data: labels.map { |e| rand(20..100)})
  end
  chart_js_line_chart(labels: labels, datasets: datasets, options: options)
end
```