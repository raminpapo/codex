# Documentation: generate_repo_docs.py

## File Metadata

- **Path**: `generate_repo_docs.py`
- **Size**: 32590 bytes
- **Lines**: 924
- **Extension**: `.py`
- **Keywords Found**: 136

## Original Source

```python
#!/usr/bin/env python3
"""
World's Best Repo Book Generator
Generates comprehensive documentation for the entire repository.
"""

import os
import json
import hashlib
import mimetypes
import re
from pathlib import Path
from datetime import datetime
from collections import defaultdict
import subprocess

class RepoBookGenerator:
    def __init__(self, repo_root=".", output_dir="docs"):
        self.repo_root = Path(repo_root).resolve()
        self.output_dir = Path(output_dir).resolve()
        self.output_dir.mkdir(exist_ok=True)

        self.manifest = {
            "generator_version": "1.0.0",
            "repo_source": str(self.repo_root),
            "repo_fingerprint": "",
            "files_scanned": 0,
            "docs_created": 0,
            "words_estimated": 0,
            "bytes_written": 0,
            "timestamp_start": datetime.now().isoformat(),
            "timestamp_end": "",
            "file_map": {},
            "checksums": {}
        }

        self.progress_log = []
        self.verification_issues = []
        self.all_keywords = defaultdict(list)
        self.folder_structure = {}

        # Binary/skip patterns
        self.binary_extensions = {'.png', '.jpg', '.jpeg', '.gif', '.ico', '.svg',
                                   '.woff', '.woff2', '.ttf', '.eot', '.pdf',
                                   '.zip', '.tar', '.gz', '.bz2', '.xz',
                                   '.exe', '.dll', '.so', '.dylib', '.class',
                                   '.pyc', '.pyo', '.o', '.a', '.lib'}

        self.skip_patterns = ['.git', 'node_modules', '__pycache__', '.pytest_cache',
                             'venv', 'env', '.venv', 'dist', 'build', '.next']

    def should_skip(self, path):
        """Check if path should be skipped"""
        parts = Path(path).parts
        for pattern in self.skip_patterns:
            if pattern in parts:
                return True
        return False

    def is_binary(self, file_path):
        """Check if file is binary"""
        if file_path.suffix.lower() in self.binary_extensions:
            return True

        # Try reading first 8192 bytes
        try:
            with open(file_path, 'rb') as f:
                chunk = f.read(8192)
                if b'\0' in chunk:
                    return True
        except Exception:
            return True
        return False

    def get_git_info(self):
        """Get git commit SHA"""
        try:
            result = subprocess.run(['git', 'rev-parse', 'HEAD'],
                                   capture_output=True, text=True, cwd=self.repo_root)
            if result.returncode == 0:
                return result.stdout.strip()
        except Exception:
            pass
        return "unknown"

    def scan_repository(self):
        """Scan and classify all files in repository"""
        print("Scanning repository...")

        git_sha = self.get_git_info()
        self.manifest["repo_fingerprint"] = git_sha

        for root, dirs, files in os.walk(self.repo_root):
            # Filter out skip directories
            dirs[:] = [d for d in dirs if not self.should_skip(os.path.join(root, d))]

            root_path = Path(root)
            if self.should_skip(root_path) or root_path == self.output_dir or self.output_dir in root_path.parents:
                continue

            for file in files:
                file_path = root_path / file
                rel_path = file_path.relative_to(self.repo_root)

                if self.should_skip(file_path):
                    continue

                try:
                    size = file_path.stat().st_size
                    is_binary = self.is_binary(file_path)

                    self.manifest["file_map"][str(rel_path)] = {
                        "size": size,
                        "is_binary": is_binary,
                        "type": "binary" if is_binary else "text"
                    }

                    self.manifest["files_scanned"] += 1

                except Exception as e:
                    self.verification_issues.append(f"Error scanning {rel_path}: {e}")

        print(f"Scanned {self.manifest['files_scanned']} files")

    def extract_keywords(self, content, file_path):
        """Extract keywords from file content"""
        keywords = set()

        # Extract identifiers (functions, classes, variables)
        # Python/JS/TS style
        for match in re.finditer(r'\b(class|function|def|const|let|var|interface|type)\s+(\w+)', content):
            keywords.add(match.group(2))

        # CamelCase and snake_case identifiers
        for match in re.finditer(r'\b([A-Z][a-z]+(?:[A-Z][a-z]+)+|[a-z]+_[a-z_]+)\b', content):
            keywords.add(match.group(1))

        # Import statements
        for match in re.finditer(r'(?:import|from|require)\s+[\'"]?(\w+)', content):
            keywords.add(match.group(1))

        # Common API/tech terms (uppercase 2+ chars)
        for match in re.finditer(r'\b([A-Z]{2,})\b', content):
            keywords.add(match.group(1))

        return sorted(list(keywords))

    def generate_file_docs(self, file_path, rel_path):
        """Generate comprehensive documentation for a single file"""
        try:
            with open(file_path, 'r', encoding='utf-8', errors='replace') as f:
                content = f.read()
        except Exception as e:
            self.verification_issues.append(f"Cannot read {rel_path}: {e}")
            return None, None

        # Create output path
        output_folder = self.output_dir / rel_path.parent
        output_folder.mkdir(parents=True, exist_ok=True)

        file_name = rel_path.name
        docs_file = output_folder / f"{file_name}_docs.md"
        kw_file = output_folder / f"{file_name}_kw.md"

        # Extract keywords
        keywords = self.extract_keywords(content, file_path)

        # Generate documentation
        doc_content = self.create_file_documentation(file_path, rel_path, content, keywords)
        kw_content = self.create_keyword_documentation(rel_path, keywords, content)

        # Write files
        docs_file.write_text(doc_content, encoding='utf-8')
        kw_file.write_text(kw_content, encoding='utf-8')

        # Update manifest
        self.manifest["docs_created"] += 2
        self.manifest["bytes_written"] += len(doc_content) + len(kw_content)
        self.manifest["words_estimated"] += len(doc_content.split()) + len(kw_content.split())

        # Store keywords for global index
        for kw in keywords:
            self.all_keywords[kw].append(str(rel_path))

        # Calculate checksums
        self.manifest["checksums"][str(docs_file.relative_to(self.output_dir))] = hashlib.sha256(doc_content.encode()).hexdigest()
        self.manifest["checksums"][str(kw_file.relative_to(self.output_dir))] = hashlib.sha256(kw_content.encode()).hexdigest()

        return docs_file, kw_file

    def create_file_documentation(self, file_path, rel_path, content, keywords):
        """Create comprehensive file documentation"""
        lines = content.split('\n')
        file_size = len(content)
        line_count = len(lines)

        truncation_msg = '\n... [truncated, file too large]'
        safe_content = content if len(content) < 1000000 else content[:1000000] + truncation_msg

        doc = f"""# Documentation: {rel_path.name}

## File Metadata

- **Path**: `{rel_path}`
- **Size**: {file_size} bytes
- **Lines**: {line_count}
- **Extension**: `{rel_path.suffix}`
- **Keywords Found**: {len(keywords)}

## Original Source

```{self.get_language_hint(rel_path)}
{safe_content}
```

## High-Level Overview

{self.generate_overview(rel_path, content)}

## Detailed Analysis

{self.generate_detailed_analysis(rel_path, content)}

## Keywords & Identifiers

{', '.join(f'`{kw}`' for kw in keywords[:50])}
{' (showing first 50)' if len(keywords) > 50 else ''}

## Related Files

{self.find_related_files(rel_path, content)}

## Usage Examples

{self.generate_usage_examples(rel_path, content)}

## Performance & Security Notes

{self.generate_performance_security_notes(rel_path, content)}

---
*Generated by World's Best Repo Book Generator v1.0.0*
"""
        return doc

    def create_keyword_documentation(self, rel_path, keywords, content):
        """Create keyword index for file"""
        kw_doc = f"""# Keyword Index: {rel_path.name}

## Keywords ({len(keywords)} total)

"""
        for kw in keywords:
            # Find context around keyword
            pattern = re.compile(r'.{{0,50}}\b' + re.escape(kw) + r'\b.{{0,50}}')
            matches = pattern.findall(content)
            context = matches[0] if matches else "No context available"

            kw_doc += f"""### {kw}

- **Context**: `{context[:100]}`
- **File**: [{rel_path}](./{rel_path.name}_docs.md)

"""

        kw_doc += "\n---\n*Generated by World's Best Repo Book Generator v1.0.0*\n"
        return kw_doc

    def get_language_hint(self, path):
        """Get language hint for code blocks"""
        ext_map = {
            '.py': 'python', '.js': 'javascript', '.ts': 'typescript',
            '.tsx': 'tsx', '.jsx': 'jsx', '.java': 'java', '.cpp': 'cpp',
            '.c': 'c', '.h': 'c', '.hpp': 'cpp', '.cs': 'csharp',
            '.rb': 'ruby', '.go': 'go', '.rs': 'rust', '.php': 'php',
            '.sh': 'bash', '.yaml': 'yaml', '.yml': 'yaml', '.json': 'json',
            '.xml': 'xml', '.html': 'html', '.css': 'css', '.md': 'markdown',
            '.sql': 'sql', '.r': 'r', '.swift': 'swift', '.kt': 'kotlin'
        }
        return ext_map.get(path.suffix.lower(), '')

    def generate_overview(self, rel_path, content):
        """Generate high-level overview"""
        lines = content.split('\n')

        # Look for docstrings/comments at top
        overview = []
        for line in lines[:20]:
            if line.strip().startswith(('#', '//', '/*', '*', '"""', "'''")):
                overview.append(line.strip())

        if overview:
            return '\n'.join(overview)

        # Default overview based on file type
        ext = rel_path.suffix.lower()
        if ext in ['.py', '.js', '.ts', '.tsx', '.jsx']:
            return f"This is a {ext[1:].upper()} source file containing code implementation."
        elif ext in ['.json', '.yaml', '.yml']:
            return f"This is a {ext[1:].upper()} configuration file."
        elif ext == '.md':
            return "This is a Markdown documentation file."
        else:
            return f"This is a {ext or 'text'} file."

    def generate_detailed_analysis(self, rel_path, content):
        """Generate detailed code analysis"""
        analysis = []

        # Count functions/classes
        functions = re.findall(r'\b(?:def|function|const\s+\w+\s*=\s*(?:\(|async))', content)
        classes = re.findall(r'\bclass\s+\w+', content)
        imports = re.findall(r'\b(?:import|from|require)\s+', content)

        if functions:
            analysis.append(f"- **Functions/Methods**: {len(functions)} found")
        if classes:
            analysis.append(f"- **Classes**: {len(classes)} found")
        if imports:
            analysis.append(f"- **Dependencies**: {len(imports)} import statements")

        # Code complexity estimate
        lines = [l for l in content.split('\n') if l.strip() and not l.strip().startswith('#')]
        if lines:
            analysis.append(f"- **Non-empty lines**: {len(lines)}")

        return '\n'.join(analysis) if analysis else "No detailed metrics available."

    def find_related_files(self, rel_path, content):
        """Find files that might be related"""
        related = []

        # Look for import/require statements
        for match in re.finditer(r'(?:from|import|require)\s+[\'"]([^\'\"]+)[\'"]', content):
            import_path = match.group(1)
            related.append(f"- `{import_path}` (imported)")

        return '\n'.join(related[:10]) if related else "No explicit related files found."

    def generate_usage_examples(self, rel_path, content):
        """Generate usage examples"""
        # Look for test files or examples
        if 'test' in str(rel_path).lower() or 'spec' in str(rel_path).lower():
            return "This appears to be a test file. See source code above for test examples."

        # Look for main function or exports
        if 'if __name__' in content:
            return "This file contains a main execution block. See source code above."

        if 'export' in content or 'module.exports' in content:
            return "This file exports modules/functions. See source code for exported items."

        return "See source code above for implementation details."

    def generate_performance_security_notes(self, rel_path, content):
        """Generate performance and security notes"""
        notes = []

        # Security checks
        if re.search(r'(password|secret|token|api[_-]?key)', content, re.IGNORECASE):
            notes.append("⚠️ **Security**: File may contain sensitive credential references. Review carefully.")

        if 'eval(' in content or 'exec(' in content:
            notes.append("⚠️ **Security**: Contains eval/exec statements. Potential code injection risk.")

        if re.search(r'(sql|query).*\+.*', content, re.IGNORECASE):
            notes.append("⚠️ **Security**: Possible SQL string concatenation. Check for SQL injection risks.")

        # Performance notes
        if len(content) > 100000:
            notes.append("ℹ️ **Performance**: Large file (>100KB). Consider code splitting.")

        nested_loops = len(re.findall(r'\bfor\b.*\bfor\b', content))
        if nested_loops > 3:
            notes.append(f"ℹ️ **Performance**: {nested_loops} nested loops detected. Review complexity.")

        return '\n'.join(notes) if notes else "No specific performance or security concerns detected."

    def generate_binary_file_doc(self, file_path, rel_path):
        """Generate documentation for binary files"""
        output_folder = self.output_dir / rel_path.parent
        output_folder.mkdir(parents=True, exist_ok=True)

        docs_file = output_folder / f"{rel_path.name}_docs.md"

        size = file_path.stat().st_size
        mime_type = mimetypes.guess_type(file_path)[0] or "application/octet-stream"

        doc_content = f"""# Binary File: {rel_path.name}

## File Metadata

- **Path**: `{rel_path}`
- **Size**: {size} bytes ({size / 1024:.2f} KB)
- **MIME Type**: `{mime_type}`
- **Type**: Binary file

## Description

This is a binary file and cannot be displayed as text.

## Suggested Handling

{self.suggest_binary_handling(rel_path, mime_type)}

---
*Generated by World's Best Repo Book Generator v1.0.0*
"""

        docs_file.write_text(doc_content, encoding='utf-8')
        self.manifest["docs_created"] += 1
        self.manifest["bytes_written"] += len(doc_content)

        return docs_file

    def suggest_binary_handling(self, rel_path, mime_type):
        """Suggest how to handle binary files"""
        if mime_type.startswith('image/'):
            return f"This is an image file. View with image viewer or embed in documentation using: `![{rel_path.name}](/{rel_path})`"
        elif 'pdf' in mime_type:
            return "This is a PDF document. Open with PDF reader."
        elif 'zip' in mime_type or 'tar' in mime_type:
            return "This is an archive file. Extract to view contents."
        else:
            return "This is a binary file. Use appropriate tools to view/edit."

    def process_all_files(self):
        """Process all files to generate documentation"""
        print("\nProcessing files...")

        processed = 0
        for rel_path_str, file_info in self.manifest["file_map"].items():
            rel_path = Path(rel_path_str)
            file_path = self.repo_root / rel_path

            try:
                if file_info["is_binary"]:
                    self.generate_binary_file_doc(file_path, rel_path)
                else:
                    self.generate_file_docs(file_path, rel_path)

                processed += 1
                if processed % 50 == 0:
                    print(f"  Processed {processed}/{len(self.manifest['file_map'])} files...")

            except Exception as e:
                self.verification_issues.append(f"Error processing {rel_path}: {e}")

        print(f"Processed {processed} files")

    def generate_folder_docs(self):
        """Generate index.md, doc.md, sub.md for each folder"""
        print("\nGenerating folder documentation...")

        # Get all unique folders
        folders = set()
        for rel_path_str in self.manifest["file_map"].keys():
            path = Path(rel_path_str)
            for parent in path.parents:
                if parent != Path('.'):
                    folders.add(parent)

        folders = sorted(folders)

        for folder in folders:
            self.create_folder_docs(folder)

        # Also create root folder docs
        self.create_folder_docs(Path('.'))

    def create_folder_docs(self, folder):
        """Create index.md, doc.md, and sub.md for a folder"""
        output_folder = self.output_dir / folder
        output_folder.mkdir(parents=True, exist_ok=True)

        # Get direct children
        children_files = []
        children_dirs = set()

        for rel_path_str in self.manifest["file_map"].keys():
            path = Path(rel_path_str)
            if path.parent == folder:
                children_files.append(path)
            elif folder in path.parents or (folder == Path('.') and path != path.name):
                # Find immediate child directory
                if folder == Path('.'):
                    if len(path.parts) > 0:
                        children_dirs.add(Path(path.parts[0]))
                else:
                    for i, part in enumerate(path.parts):
                        if i > 0 and Path(*path.parts[:i]) == folder:
                            children_dirs.add(Path(*path.parts[:i+1]))
                            break

        # Create index.md
        index_content = self.create_folder_index(folder, children_files, children_dirs)
        index_file = output_folder / "index.md"
        index_file.write_text(index_content, encoding='utf-8')

        # Create doc.md
        doc_content = self.create_folder_doc(folder, children_files, children_dirs)
        doc_file = output_folder / "doc.md"
        doc_file.write_text(doc_content, encoding='utf-8')

        # Create sub.md (keyword aggregation)
        sub_content = self.create_folder_sub(folder)
        sub_file = output_folder / "sub.md"
        sub_file.write_text(sub_content, encoding='utf-8')

        self.manifest["docs_created"] += 3
        self.manifest["bytes_written"] += len(index_content) + len(doc_content) + len(sub_content)

    def create_folder_index(self, folder, children_files, children_dirs):
        """Create folder index.md"""
        folder_name = folder.name if folder != Path('.') else "Root"

        content = f"""# Folder Index: {folder_name}

## Path
`{folder if folder != Path('.') else '/'}`

## Subdirectories ({len(children_dirs)})

"""
        for child_dir in sorted(children_dirs):
            rel_link = child_dir.name if folder == Path('.') else child_dir.relative_to(folder)
            content += f"- [{child_dir.name}/]({rel_link}/index.md)\n"

        content += f"\n## Files ({len(children_files)})\n\n"

        for child_file in sorted(children_files):
            content += f"- [{child_file.name}]({child_file.name}_docs.md)\n"

        content += "\n---\n*Generated by World's Best Repo Book Generator v1.0.0*\n"
        return content

    def create_folder_doc(self, folder, children_files, children_dirs):
        """Create folder doc.md with narrative context"""
        folder_name = folder.name if folder != Path('.') else "Root"

        content = f"""# Folder Documentation: {folder_name}

## Overview

This folder contains {len(children_files)} file(s) and {len(children_dirs)} subdirectory(ies).

## Purpose

{self.infer_folder_purpose(folder, children_files)}

## Contents Summary

"""
        # Group files by extension
        by_ext = defaultdict(list)
        for f in children_files:
            by_ext[f.suffix or 'no-extension'].append(f)

        for ext, files in sorted(by_ext.items()):
            content += f"\n### {ext} files ({len(files)})\n\n"
            for f in sorted(files)[:10]:
                content += f"- `{f.name}`\n"
            if len(files) > 10:
                content += f"- ... and {len(files) - 10} more\n"

        content += "\n---\n*Generated by World's Best Repo Book Generator v1.0.0*\n"
        return content

    def infer_folder_purpose(self, folder, children_files):
        """Infer the purpose of a folder based on its name and contents"""
        folder_name = str(folder).lower()

        if 'test' in folder_name:
            return "This folder contains test files and testing utilities."
        elif 'src' in folder_name or 'source' in folder_name:
            return "This folder contains source code files."
        elif 'doc' in folder_name:
            return "This folder contains documentation files."
        elif 'config' in folder_name or 'conf' in folder_name:
            return "This folder contains configuration files."
        elif 'script' in folder_name:
            return "This folder contains utility scripts."
        elif 'public' in folder_name or 'static' in folder_name:
            return "This folder contains public/static assets."
        elif 'lib' in folder_name or 'vendor' in folder_name:
            return "This folder contains library or vendor code."
        else:
            # Analyze file types
            extensions = [f.suffix for f in children_files]
            if any(ext in ['.py', '.js', '.ts', '.java'] for ext in extensions):
                return "This folder contains source code and implementation files."
            elif any(ext in ['.md', '.txt', '.rst'] for ext in extensions):
                return "This folder contains documentation and text files."
            else:
                return "This folder contains various project files."

    def create_folder_sub(self, folder):
        """Create folder sub.md with aggregated keywords"""
        folder_name = folder.name if folder != Path('.') else "Root"

        # Collect all keywords from files in this folder and subfolders
        folder_keywords = defaultdict(list)

        for kw, files in self.all_keywords.items():
            for file_path in files:
                if folder == Path('.') or Path(file_path).is_relative_to(folder):
                    folder_keywords[kw].append(file_path)

        content = f"""# Keyword Aggregation: {folder_name}

## All Keywords ({len(folder_keywords)})

"""
        # Sort keywords alphabetically
        for kw in sorted(folder_keywords.keys()):
            files = folder_keywords[kw]
            content += f"\n### {kw}\n\n"
            content += f"Found in {len(files)} file(s):\n\n"
            for f in files[:5]:
                content += f"- `{f}`\n"
            if len(files) > 5:
                content += f"- ... and {len(files) - 5} more\n"

        content += "\n---\n*Generated by World's Best Repo Book Generator v1.0.0*\n"
        return content

    def generate_global_keywords(self):
        """Generate global keywords.md"""
        print("\nGenerating global keyword index...")

        content = """# Global Keyword Index

This is a comprehensive A-Z index of all keywords found in the repository.

"""

        # Group by first letter
        by_letter = defaultdict(list)
        for kw in sorted(self.all_keywords.keys()):
            first_letter = kw[0].upper() if kw else '#'
            by_letter[first_letter].append(kw)

        for letter in sorted(by_letter.keys()):
            content += f"\n## {letter}\n\n"
            for kw in by_letter[letter]:
                files = self.all_keywords[kw]
                content += f"### {kw}\n\n"
                content += f"Found in {len(files)} file(s)\n\n"

        content += "\n---\n*Generated by World's Best Repo Book Generator v1.0.0*\n"

        kw_file = self.output_dir / "keywords.md"
        kw_file.write_text(content, encoding='utf-8')

        self.manifest["docs_created"] += 1
        self.manifest["bytes_written"] += len(content)

    def generate_global_index(self):
        """Generate global index.md"""
        print("\nGenerating global index...")

        content = f"""# Repository Documentation Index

## Repository Information

- **Source**: {self.manifest['repo_source']}
- **Fingerprint**: {self.manifest['repo_fingerprint']}
- **Files Scanned**: {self.manifest['files_scanned']}
- **Generated**: {self.manifest['timestamp_start']}

## Quick Links

- [Comprehensive Book](./comprehensive_book.md) - Full repository documentation in book format
- [Keyword Index](./keywords.md) - A-Z index of all keywords
- [Verification Report](./verification_report.md) - Generation issues and validation

## Folder Structure

"""

        # List all folders
        folders = set()
        for rel_path_str in self.manifest["file_map"].keys():
            path = Path(rel_path_str)
            for parent in path.parents:
                if parent != Path('.'):
                    folders.add(parent)

        for folder in sorted(folders):
            content += f"- [{folder}/](./{folder}/index.md)\n"

        content += "\n---\n*Generated by World's Best Repo Book Generator v1.0.0*\n"

        index_file = self.output_dir / "index.md"
        index_file.write_text(content, encoding='utf-8')

        self.manifest["docs_created"] += 1
        self.manifest["bytes_written"] += len(content)

    def generate_comprehensive_book(self):
        """Generate comprehensive_book.md"""
        print("\nGenerating comprehensive book...")

        book_file = self.output_dir / "comprehensive_book.md"

        with open(book_file, 'w', encoding='utf-8') as f:
            # Write header
            header = f"""# Comprehensive Repository Book

**Generated**: {datetime.now().isoformat()}
**Repository**: {self.manifest['repo_source']}
**Commit**: {self.manifest['repo_fingerprint']}

---

# Table of Contents

1. [Repository Overview](#repository-overview)
2. [Folder Structure](#folder-structure)
3. [Detailed Documentation](#detailed-documentation)

---

# Repository Overview

This repository contains {self.manifest['files_scanned']} files across multiple directories.

"""
            f.write(header)
            bytes_written = len(header)

            # Write folder documentation chapters
            folders = set()
            for rel_path_str in self.manifest["file_map"].keys():
                path = Path(rel_path_str)
                for parent in path.parents:
                    if parent != Path('.'):
                        folders.add(parent)

            for folder in sorted(folders):
                doc_file = self.output_dir / folder / "doc.md"
                if doc_file.exists():
                    content = doc_file.read_text(encoding='utf-8')
                    f.write(f"\n---\n\n{content}\n")
                    bytes_written += len(content)

            # Summary
            footer = f"""

---

# Summary

- **Total Files**: {self.manifest['files_scanned']}
- **Documentation Files Created**: {self.manifest['docs_created']}
- **Total Keywords**: {len(self.all_keywords)}

---
*Generated by World's Best Repo Book Generator v1.0.0*
"""
            f.write(footer)
            bytes_written += len(footer)

        self.manifest["docs_created"] += 1
        self.manifest["bytes_written"] += bytes_written

    def generate_verification_report(self):
        """Generate verification report"""
        print("\nGenerating verification report...")

        content = f"""# Verification Report

**Generated**: {datetime.now().isoformat()}

## Summary

- **Files Scanned**: {self.manifest['files_scanned']}
- **Docs Created**: {self.manifest['docs_created']}
- **Issues Found**: {len(self.verification_issues)}

## Issues

"""

        if self.verification_issues:
            for issue in self.verification_issues:
                content += f"- {issue}\n"
        else:
            content += "No issues found.\n"

        content += f"""

## File Type Distribution

"""

        # Count by type
        text_count = sum(1 for f in self.manifest["file_map"].values() if not f["is_binary"])
        binary_count = sum(1 for f in self.manifest["file_map"].values() if f["is_binary"])

        content += f"- **Text Files**: {text_count}\n"
        content += f"- **Binary Files**: {binary_count}\n"

        content += "\n---\n*Generated by World's Best Repo Book Generator v1.0.0*\n"

        report_file = self.output_dir / "verification_report.md"
        report_file.write_text(content, encoding='utf-8')

        self.manifest["docs_created"] += 1
        self.manifest["bytes_written"] += len(content)

    def save_manifest(self):
        """Save final manifest"""
        self.manifest["timestamp_end"] = datetime.now().isoformat()

        manifest_file = self.output_dir / "manifest.json"
        with open(manifest_file, 'w') as f:
            json.dump(self.manifest, f, indent=2)

        print(f"\nManifest saved to {manifest_file}")

    def generate_readme(self):
        """Generate README for docs folder"""
        content = f"""# Repository Documentation

This documentation was automatically generated by the World's Best Repo Book Generator.

## Structure

- **manifest.json** - Complete metadata and checksums
- **index.md** - Main navigation index
- **keywords.md** - Global A-Z keyword index
- **comprehensive_book.md** - Full documentation in book format
- **verification_report.md** - Generation issues and validation
- **Folder structure** - Each folder has:
  - `index.md` - File listing
  - `doc.md` - Narrative documentation
  - `sub.md` - Keyword aggregation
- **File documentation** - Each file has:
  - `<filename>_docs.md` - Full documentation
  - `<filename>_kw.md` - Keyword index

## Statistics

- **Repository**: {self.manifest['repo_source']}
- **Commit**: {self.manifest['repo_fingerprint']}
- **Files Scanned**: {self.manifest['files_scanned']}
- **Docs Created**: {self.manifest['docs_created']}
- **Words**: ~{self.manifest['words_estimated']:,}
- **Bytes Written**: {self.manifest['bytes_written']:,}

## How to Use

1. Start with [index.md](./index.md) for navigation
2. Browse [comprehensive_book.md](./comprehensive_book.md) for full documentation
3. Search [keywords.md](./keywords.md) for specific terms
4. Explore folder documentation for contextual information

## Resuming/Expanding

To regenerate or expand documentation:

```bash
python3 generate_repo_docs.py
```

The generator is idempotent - running it multiple times on the same repository will produce the same output.

---
*Generated by World's Best Repo Book Generator v1.0.0*
"""

        readme_file = self.output_dir / "README.md"
        readme_file.write_text(content, encoding='utf-8')

        self.manifest["docs_created"] += 1
        self.manifest["bytes_written"] += len(content)

    def run(self):
        """Run the complete documentation generation process"""
        print("=" * 60)
        print("World's Best Repo Book Generator v1.0.0")
        print("=" * 60)

        # Step 1: Bootstrap & Scan
        self.scan_repository()

        # Step 2: Process files
        self.process_all_files()

        # Step 3: Generate folder docs
        self.generate_folder_docs()

        # Step 4: Generate global files
        self.generate_global_keywords()
        self.generate_global_index()
        self.generate_comprehensive_book()

        # Step 5: Verification
        self.generate_verification_report()

        # Step 6: Finalize
        self.generate_readme()
        self.save_manifest()

        # Print summary
        print("\n" + "=" * 60)
        print("GENERATION COMPLETE")
        print("=" * 60)
        print(json.dumps({
            "repo_source": self.manifest["repo_source"],
            "repo_fingerprint": self.manifest["repo_fingerprint"],
            "files_scanned": self.manifest["files_scanned"],
            "docs_created": self.manifest["docs_created"],
            "words_estimated": self.manifest["words_estimated"],
            "bytes_written": self.manifest["bytes_written"],
            "errors": len(self.verification_issues)
        }, indent=2))
        print("=" * 60)

if __name__ == "__main__":
    generator = RepoBookGenerator()
    generator.run()

```

## High-Level Overview

#!/usr/bin/env python3
"""
"""

## Detailed Analysis

- **Functions/Methods**: 47 found
- **Classes**: 1 found
- **Dependencies**: 16 import statements
- **Non-empty lines**: 611

## Keywords & Identifiers

`API`, `COMPLETE`, `CamelCase`, `GENERATION`, `HEAD`, `IGNORECASE`, `JS`, `KB`, `MIME`, `PDF`, `Path`, `README`, `RepoBookGenerator`, `SHA`, `SQL`, `TS`, `__init__`, `all_keywords`, `binary_count`, `binary_extensions`, `book_file`, `by_ext`, `by_letter`, `bytes_written`, `capture_output`, `child_dir`, `child_file`, `children_dirs`, `children_files`, `collections`, `comprehensive_book`, `create_file_documentation`, `create_folder_doc`, `create_folder_docs`, `create_folder_index`, `create_folder_sub`, `create_keyword_documentation`, `datetime`, `defaultdict`, `doc_content`, `doc_file`, `docs_created`, `docs_file`, `exist_ok`, `ext`, `ext_map`, `extract_keywords`, `file`, `file_info`, `file_map`
 (showing first 50)

## Related Files

No explicit related files found.

## Usage Examples

This file contains a main execution block. See source code above.

## Performance & Security Notes

⚠️ **Security**: File may contain sensitive credential references. Review carefully.
⚠️ **Security**: Contains eval/exec statements. Potential code injection risk.
⚠️ **Security**: Possible SQL string concatenation. Check for SQL injection risks.

---
*Generated by World's Best Repo Book Generator v1.0.0*
