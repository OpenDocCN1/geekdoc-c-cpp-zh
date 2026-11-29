framework, NIFF, is a base-data-free G-FSOD method. NIFF offers several advantages by eliminating the need for storing and replaying base images.

Firstly, NIFF respects privacy constraints by not requiring the storage of sensitive base images. This is particularly beneficial in scenarios where privacy and data protection are paramount, such as in sensitive domains or applications involving personal data.

Secondly, NIFF significantly reduces the memory footprint associated with G-FSOD. Instead of storing and using base images, a standalone generator that forges base instance-level features is introduced. The generator has a negligible memory footprint of approximately 4MB, which is two orders of magnitude lower than the memory required for storing and finetuning base images.

The main contribution lies in the proposed two-stage DFKD paradigm that leverages a tailored standalone feature generator. Specifically, during generator training, the generator aligns class-wise statistics in the RoI-head to forge base instance-level features. By leveraging the proposed base feature generator and knowledge distillation approaches, NIFF surpasses replay-based methods without needing base data.

In summary, NIFF represents a promising step towards more efficient and privacy-conscious G-FSOD methods. By eliminating the reliance on base images, NIFF offers a scalable and memory-efficient solution for continual object detection, making it suitable for real-world applications with privacy considerations and limited computational resources.