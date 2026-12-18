<div align="center">

<a href="https://hexlet.io/?utm_source=github&utm_medium=link&utm_campaign=ruby-points">
    <picture>
        <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Hexlet/brand-assets/master/images/svg/hexlet_wordmark_white_rus.svg">
        <img src="https://raw.githubusercontent.com/Hexlet/brand-assets/master/images/svg/hexlet_wordmark_primary_rus.svg" alt="Хекслет" height="64">
    </picture>
</a>

# ruby-points

[![CI](https://github.com/hexlet-components/ruby-points/actions/workflows/ci.yml/badge.svg)](https://github.com/hexlet-components/ruby-points/actions/workflows/ci.yml)
[![Check](https://github.com/hexlet-components/ruby-points/actions/workflows/check.yml/badge.svg)](https://github.com/hexlet-components/ruby-points/actions/workflows/check.yml)

</div>

Проект создаёт и поддерживает команда [Хекслета](https://hexlet.io/?utm_source=github&utm_medium=link&utm_campaign=ruby-points), образовательного проекта.

## Install

```bash
gem install hexlet-points
```

## Usage example

```ruby
require 'points'

point = Point.make(4, 5)

puts get_x(point) # => 4
puts get_y(point) # => 5

puts get_quadrant(point) # => 1

puts to_string(point) # => '(4, 5)'
```
