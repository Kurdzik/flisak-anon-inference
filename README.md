# flisak-anon-inference (archived)

This repository is archived. Its code now lives in two repositories, one per language, each with its own model:

| Language | Code | Model |
|---|---|---|
| Polish | [Kurdzik/flisak-anon-pl-inference](https://github.com/Kurdzik/flisak-anon-pl-inference) | [Kurdzik/flisak-anon](https://huggingface.co/Kurdzik/flisak-anon) |
| English | [Kurdzik/flisak-anon-en-inference](https://github.com/Kurdzik/flisak-anon-en-inference) | [Kurdzik/flisak-anon-en](https://huggingface.co/Kurdzik/flisak-anon-en) |

Use the new repositories for new installs. The HTTP API is the same (contract 1.2). Three things differ:

- each repository serves one language, so `ANON_LANGUAGE` is gone;
- on Polish, `flisak-anon` is now 0.1.1, the same weights as 0.1.0 in one file, so the model id to send is
  `flisak-anon-0.1.1`;
- the model is one Compose service, `model`, and the API another, `anonymizer`.

The last version of the code here is 0.1.2. It keeps working, but it gets no more changes. The code is under the
[Apache License 2.0](LICENSE); the models are under CC BY 4.0, on their cards.
