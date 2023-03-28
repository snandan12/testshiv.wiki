<!DOCTYPE html>
<html prefix="og: https://ogp.me/ns#">

<head>
  <title>Robinhood | Travel</title>
  <meta name="title" content="Robinhood | Travel">
  <meta name="description" content="หมดกังวลทุกเรื่องการจอง พร้อมข้อเสนอสุดคุ้ม ทั้งโรงแรม ตั๋วเครื่องบิน รถเช่า กิจกรรม ประกันการเดินทาง">

  <!-- Facebook, Line Meta Tags -->
  <meta property="og:type" content="article">
  <meta property="og:title" content="Robinhood | Travel">
  <meta property="og:description" content="หมดกังวลทุกเรื่องการจอง พร้อมข้อเสนอสุดคุ้ม ทั้งโรงแรม ตั๋วเครื่องบิน รถเช่า กิจกรรม ประกันการเดินทาง">
  <meta property="og:image" content="https://static.robinhood.in.th/static/content/images/sharelink/RBH_OTA.jpg">
  <meta property="og:image:height" content="300">
  <meta property="og:image:width" content="400">

  <!-- Twitter Meta Tags -->
  <meta property="twitter:card" content="summary_large_image">
  <meta property="twitter:title" content="Robinhood | Travel">
  <meta property="twitter:description" content="หมดกังวลทุกเรื่องการจอง พร้อมข้อเสนอสุดคุ้ม ทั้งโรงแรม ตั๋วเครื่องบิน รถเช่า กิจกรรม ประกันการเดินทาง">
  <meta property="twitter:image" content="https://static.robinhood.in.th/static/content/images/sharelink/RBH_OTA.jpg">

  <meta http-equiv="Content-Type" content="text/html; charset=UTF-8">
  <meta name="viewport" content="user-scalable=no, initial-scale=1, maximum-scale=1, minimum-scale=1">
  <script src="./robinhood_app_link_files/f(1).txt"></script>
</head>

<body>
  <!-- The core Firebase JS SDK is always required and must be listed first -->
  <!-- <script src="https://www.gstatic.com/firebasejs/7.24.0/firebase-app.js"></script> -->

  <!-- TODO: Add SDKs for Firebase products that you want to use
       https://firebase.google.com/docs/web/setup#available-libraries -->
  <!-- <script src="https://www.gstatic.com/firebasejs/7.24.0/firebase-analytics.js"></script> -->

  <script>
    // Your web app's Firebase configuration
    // For Firebase JS SDK v7.20.0 and later, measurementId is optional
    // var firebaseConfig = {
    //   apiKey: "AIzaSyCU56Stgl65_pqVikUGHJZIf0lvOecYWqI",
    //   authDomain: "consumer-app-link.firebaseapp.com",
    //   databaseURL: "https://consumer-app-link.firebaseio.com",
    //   projectId: "consumer-app-link",
    //   storageBucket: "consumer-app-link.appspot.com",
    //   messagingSenderId: "265939480727",
    //   appId: "1:265939480727:web:53ef0573416c745c83b9d2",
    //   measurementId: "G-9WTLRXZ3VX"
    // };
    // Initialize Firebase
    // firebase.initializeApp(firebaseConfig);
    // firebase.analytics();
  </script>

  <span id="osName"></span>
  <script src="./robinhood_app_link_files/jquery.min.js"></script>
  <script>
    /*!
     * jquery-visibility v1.0.12
     * Page visibility shim for jQuery.
     *
     * Project Website: http://mths.be/visibility
     *
     * @version 1.0.12
     * @license MIT.
     * @author Mathias Bynens - @mathias
     * @author Jan Paepke - @janpaepke
     */
    ; (function (root, factory) {
      if (typeof define === 'function' && define.amd) {
        // AMD. Register as an anonymous module.
        define(['jquery'], function ($) {
          return factory(root, $);
        });
      } else if (typeof exports === 'object') {
        // Node/CommonJS
        module.exports = factory(root, require('jquery'));
      } else {
        // Browser globals
        factory(root, jQuery);
      }
    }(typeof window !== 'undefined' ? window : this, function (window, $, undefined) {
      "use strict";

      var
        document = window.document,
        property, // property name of document, that stores page visibility
        vendorPrefixes = ['webkit', 'o', 'ms', 'moz', ''],
        $support = $.support || {},
        // In Opera, `'onfocusin' in document == true`, hence the extra `hasFocus` check to detect IE-like behavior
        eventName = 'onfocusin' in document && 'hasFocus' in document ?
          'focusin focusout' :
          'focus blur';

      var prefix;
      while ((prefix = vendorPrefixes.pop()) !== undefined) {
        property = (prefix ? prefix + 'H' : 'h') + 'idden';
        $support.pageVisibility = document[property] !== undefined;
        if ($support.pageVisibility) {
          eventName = prefix + 'visibilitychange';
          break;
        }
      }

      // normalize to and update document hidden property
      function updateState() {
        if (property !== 'hidden') {
          document.hidden = $support.pageVisibility ? document[property] : undefined;
        }
      }
      updateState();

      $(/blur$/.test(eventName) ? window : document).on(eventName, function (event) {
        var type = event.type;
        var originalEvent = event.originalEvent;

        // Avoid errors from triggered native events for which `originalEvent` is
        // not available.
        if (!originalEvent) {
          return;
        }

        var toElement = originalEvent.toElement;

        // If it’s a `{focusin,focusout}` event (IE), `fromElement` and `toElement`
        // should both be `null` or `undefined`; else, the page visibility hasn’t
        // changed, but the user just clicked somewhere in the doc. In IE9, we need
        // to check the `relatedTarget` property instead.
        if (
          !/^focus./.test(type) || (
            toElement === undefined &&
            originalEvent.fromElement === undefined &&
            originalEvent.relatedTarget === undefined
          )
        ) {
          $(document).triggerHandler(
            property && document[property] || /^(?:blur|focusout)$/.test(type) ?
              'hide' :
              'show'
          );
        }
        // and update the current state
        updateState();
      });
    }));
  </script>
  <script>
    /**
     * browser-deeplink v0.1
     *
     * Author: Hampus Ohlsson, Nov 2014
     * GitHub: http://github.com/hampusohlsson/browser-deeplink
     *
     * MIT License
     */

    (function (root, factory) {
      if (typeof define === 'function' && define.amd) {
        define("deeplink", factory(root));
      } else if (typeof exports === 'object') {
        module.exports = factory(root);
      } else {
        root["deeplink"] = factory(root);
      }
    })(window || this, function (root) {

      "use strict"

      /**
       * Cannot run without DOM or user-agent
       */
      if (!root.document || !root.navigator) {
        return;
      }

      /**
       * Set up scope variables and settings
       */
      var timeout;
      var settings = {};
      var defaults = {
        iOS: {},
        android: {},
        androidDisabled: false,
        fallback: true,
        fallbackToWeb: false,
        delay: 3000,
        delta: 500
      }

      /**
       * Merge defaults with user options
       * @private
       * @param {Object} defaults Default settings
       * @param {Object} options User options
       * @returns {Object} Merged values of defaults and options
       */
      var extend = function (defaults, options) {
        var extended = {};
        for (var key in defaults) {
          extended[key] = defaults[key];
        };
        for (var key in options) {
          extended[key] = options[key];
        };
        return extended;
      };

      /**
       * Generate the app store link for iOS / Apple app store
       *
       * @private
       * @returns {String} App store itms-apps:// link
       */
      var getStoreURLiOS = function () {
        var baseurl = "itms-apps://itunes.apple.com/app/";
        var name = settings.iOS.appName;
        var id = settings.iOS.appId;
        return (id && name) ? (baseurl + name + "/id" + id + "?mt=8") : null;
      }

      /**
       * Generate the app store link for Google Play
       *
       * @private
       * @returns {String} Play store https:// link
       */
      var getStoreURLAndroid = function () {
        var baseurl = "market://details?id=";
        var id = settings.android.appId;
        return id ? (baseurl + id) : null;
      }

      /**
       * Get app store link, depending on the current platform
       *
       * @private
       * @returns {String} url
       */
      var getStoreLink = function () {
        var linkmap = {
          "ios": settings.iOS.storeUrl || getStoreURLiOS(),
          "android": settings.android.storeUrl || getStoreURLAndroid()
        }

        return linkmap[settings.platform];
      }

      /**
       * Get web fallback link, depending on the current platform
       * If none is set, default to current url
       *
       * @private
       * @returns {String} url
       */
      var getWebLink = function () {
        var linkmap = {
          "ios": settings.iOS.fallbackWebUrl || location.href,
          "android": settings.android.fallbackWebUrl || location.href
        }

        return linkmap[settings.platform];
      }

      /**
       * Check if the user-agent is Android
       *
       * @private
       * @returns {Boolean} true/false
       */
      var isAndroid = function () {
        return navigator.userAgent.match('Android');
      }

      /**
       * Check if the user-agent is iPad/iPhone/iPod
       *
       * @private
       * @returns {Boolean} true/false
       */
      var isIOS = function () {
        return navigator.userAgent.match('iPad') ||
          navigator.userAgent.match('iPhone') ||
          navigator.userAgent.match('iPod');
      }

      /**
       * Check if the user is on mobile
       *
       * @private
       * @returns {Boolean} true/false
       */
      var isMobile = function () {
        return isAndroid() || isIOS();
      }


      /**
       * Check if the user-agent is Webview in Android
       *
       * @private
       * @returns {Boolean} true/false
       */
      var isAndroidWebview = function () {
        return /(Android).*AppleWebKit.*(Build\/).*(Version\/)/i.test(navigator.userAgent)
      }

      /**
       * Check if the user-agent is Webview in iPad/iPhone/iPod
       *
       * @private
       * @returns {Boolean} true/false
       */
      var isIOSWebview = function () {
        return /(iPhone|iPod|iPad).*AppleWebKit(?!.*Safari)/i.test(navigator.userAgent)
      }

      /**
       * Check if the user is Webview on mobile
       *
       * @private
       * @returns {Boolean} true/false
       */
      var isMobileWebview = function () {
        return isAndroidWebview() || isIOSWebview();
      }

      /**
       * Timeout function that tries to open the fallback link.
       * The fallback link is either the storeUrl for the platofrm
       * or the fallbackWebUrl for the current platform.
       * The time delta comparision is to prevent the app store
       * link from opening at a later point in time. E.g. if the
       * user has your app installed, opens it, and then returns
       * to their browser later on.
       *
       * @private
       * @param {Integer} Timestamp when trying to open deeplink
       * @returns {Function} Function to be executed by setTimeout
       */
      var openFallback = function (ts) {
        return function () {
          var link = (settings.fallbackToWeb) ? getWebLink() : getStoreLink();
          var wait = settings.delay + settings.delta;
          if (typeof link === "string" && (Date.now() - ts) < wait) {
            window.location.href = link;
          }
        }
      }

      /**
       * The setup() function needs to be run before deeplinking can work,
       * as you have to provide the iOS and/or Android settings for your app.
       *
       * @public
       * @param {object} setup options
       */
      var setup = function (options) {
        settings = extend(defaults, options);

        if (isAndroid()) settings.platform = "android";
        if (isIOS()) settings.platform = "ios";
      }

      /**
       * Tries to open your app URI through a hidden iframe.
       *
       * @public
       * @param {String} Deeplink URI
       * @return {Boolean} true, if you're on a mobile device and the link was opened
       */
      var open = function (uri) {
        if (isAndroid() && settings.androidDisabled) {
          return;
        }

        if (!isMobileWebview() && settings.fallback || settings.fallbackToWeb) {
          timeout = setTimeout(openFallback(Date.now()), settings.delay);
        }
        $(document).on('hide', function () {
          clearTimeout(timeout);
        });
        window.location.href = uri;
        return true;
      }

      // Public API
      return {
        setup: setup,
        open: open,
        isMobile: isMobile
      };
    });
  </script>
  <script>
    function getParameterByName(name, url) {
      if (!url) url = window.location.href;
      name = name.replace(/[\[\]]/g, "\\$&");
      var regex = new RegExp("[?&]" + name + "(=([^#]*)|&|#|$)"),
        results = regex.exec(url);
      if (!results) return null;
      if (!results[2]) return '';
      return decodeURIComponent(results[2].replace(/\+/g, " "));
    };

    var uri = getParameterByName('URI');
    var url = getParameterByName('URL');
    var fallbackToWeb = getParameterByName('store') === 'false' ? true : false;
    var utmSource = getParameterByName('utm_source');
    var utmMedium = getParameterByName('utm_medium');
    var utmCampaign = getParameterByName('utm_campaign');
    var utmTerm = getParameterByName('utm_term');
    var utmContent = getParameterByName('utm_content');

    deeplink.setup({
      iOS: {
        storeUrl: "https://itunes.apple.com/th/app/id1526791835?mt=8",
        fallbackWebUrl: url
      },
      android: {
        appId: "th.in.robinhood",
        storeUrl: null,
        fallbackWebUrl: url
      },
      fallbackToWeb: fallbackToWeb
    });

    if (deeplink.isMobile()) {
      if (uri) {
        // var deeplinkUrl = new URL(uri);
        // if (utmSource) {
        //   deeplinkUrl.searchParams.append('utm_source', utmSource);
        // }
        // if (utmMedium) {
        //   deeplinkUrl.searchParams.append('utm_medium', utmMedium);
        // }
        // if (utmCampaign) {
        //   deeplinkUrl.searchParams.append('utm_campaign', utmCampaign);
        // }
        // if (utmTerm) {
        //   deeplinkUrl.searchParams.append('utm_term', utmTerm);
        // }
        // if (utmContent) {
        //   deeplinkUrl.searchParams.append('utm_content', utmContent);
        // }
        //deeplink.open(deeplinkUrl.toString());

        deeplink.open(uri);
        // uri.includes('robinhoodth://') ? deeplink.open(uri) : deeplink.open('https://www.robinhood.in.th');
      }
    }
    else if (url) {
      window.location.href = url;
      // window.location.href = 'https://www.robinhood.in.th';
    }
  </script>
</body>

</html>