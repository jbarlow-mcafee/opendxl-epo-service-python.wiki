# General FAQ

* [I am having trouble running the samples, what can I do to debug them?](#debugsamples)
* [I receive a timeout, "`dxlclient.exceptions.WaitTimeoutException: Timeout waiting for response to message`", when attempting to invoke an ePO command via DXL](#waittimeoutexception)
* [I receive an error similar to the following, "`Error: hostname '192.168.130.130' doesn't match 'epotestserver' (0)`", when attempting to invoke an ePO command via DXL](#hostnamemismatch)
* [I receive an error similar to the following, "`Error: [SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed (_ssl.c:590) (0)`", when attempting to invoke an ePO command via DXL](#caerror)
* [I receive an error similar to the following, "`Error: unable to locate service for request (-2147483647)`", when attempting to invoke an ePO command via DXL](#noservice)

# General

**Q:** <a name="debugsamples">I am having trouble running the samples, what can I do to debug them?</a>

>**A:** The following steps are generally useful for debugging the samples:
>  * Ensure the [prerequisites for the ePO DXL service](https://github.com/opendxl/opendxl-epo-service-python/wiki/Prerequisites) have been met.
>  * Switch from `ERROR` to `DEBUG` logging in the samples as shown below:
>
>     ```python
>     # Configure local logger
>     logging.getLogger().setLevel(logging.ERROR)
>     ```
>     
>     Change to:
>
>     ```python
>     # Configure local logger
>     logging.getLogger().setLevel(logging.DEBUG)
>     ```

**Q:** <a name="waittimeoutexception">I receive a timeout, "`dxlclient.exceptions.WaitTimeoutException: Timeout waiting for response to message`", when attempting to invoke an ePO command via DXL</a>

>**A:** This typically occurs due to the Python client not having permission to send messages to the topic associated with the ePO server.
>
> The following page provides information about authorizing clients to access the ePO DXL service:
>
> [https://opendxl.github.io/opendxl-epo-service-python/pydoc/authorization.html#client-authorization](https://opendxl.github.io/opendxl-epo-service-python/pydoc/authorization.html#client-authorization)

**Q:** <a name="hostnamemismatch">I receive an error similar to the following, "`Error: hostname '192.168.130.130' doesn't match 'epotestserver' (0)`", when attempting to invoke an ePO command via DXL</a>

>**A:** This occurs when the ``host`` specified in the service configuration file does not match the hostname in the ePO server's certificate.
>
> The following page provides information about validating the ePO server's certificate:
>
> [https://opendxl.github.io/opendxl-epo-service-python/pydoc/epocertverification.html](https://opendxl.github.io/opendxl-epo-service-python/pydoc/epocertverification.html)

**Q:** <a name="caerror">I receive an error similar to the following, "`Error: [SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed (_ssl.c:590) (0)`", when attempting to invoke an ePO command via DXL</a>

>**A:** This occurs when the CA bundle as specified in the service configuration file does not contain the certificate for the CA that signed the ePO server's certificate.
>
> The following page provides information about validating the ePO server's certificate:
>
> [https://opendxl.github.io/opendxl-epo-service-python/pydoc/epocertverification.html](https://opendxl.github.io/opendxl-epo-service-python/pydoc/epocertverification.html)

**Q:** <a name="noservice">I receive an error similar to the following, "`Error: unable to locate service for request (-2147483647)`", when attempting to invoke an ePO command via DXL</a>

>**A:** There are a couple common reasons why this error occurs:
>
> * The ePO DXL service is not running.
> * The ``uniqueId`` specified in the request (last portion of the request topic) does not match the unique identifier
> defined in the service configuration file.
> (See [Service Configuration File](https://opendxl.github.io/opendxl-epo-service-python/pydoc/configuration.html))
