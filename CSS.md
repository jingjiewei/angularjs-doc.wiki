### 1.垂直居中

    .element {

        width: 600px; height: 400px;

        position: absolute; left: 0; top: 0; right: 0; bottom: 0;

        margin: auto;    /* 有了这个就自动居中了 */

    }

### 2.sass media query

    // Map with much breakpoints

    $breakpoints: (

      small: 320px,

      medium: 600px,

      large: 768px

    );

    // Respond-To Mixin

    @mixin respond-to($breakpoint) {

      @if map-has-key($breakpoints, $breakpoint) {

        $value: map-get($breakpoints, $breakpoint);

        @media screen and (min-width: $value) {

          @content;

        }

      }

      @warning "Unknown `#{$breakpoint}` in $breakpoints";

    }

示例：

    // Sass

    .m-tabs {

      background-color: #f2f2f2;

      @include reponse-to(medium) {

        background-color: #666;

      }

    }

    // Output

    .m-tabs {

      background-color: #f2f2f2;

    }

    @media screen and (min-width: 600px) {

      background-color: #666;

    }
